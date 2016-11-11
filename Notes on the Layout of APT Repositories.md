Glossary
========
The terminology for the parts of an APT repository and related constructs
varies from source to source, with many terms having multiple meanings between
sources (and sometimes multiple meanings within the same source!).  This
project has decided to use the following terminology for describing APT
repositories:

- **archive** — The top level of a repository, also known as the "URI,"
  identified by a URI.  This is the first field in a `sources.list` entry after
  the options.

- **component** — The third level of a repository, also known as the "section"
  or "area." This is the third and following fields in a `sources.list` entry
  after the options.  Common component names include "main", "contrib",
  "non-free", "universe", "multiverse", and "restricted".

<!-- Mention the criteria by which components are normally split up -->

- **flat repository** — A repository with only two levels (archive and suite).
  Flat repositories are identified as such in `sources.list` entries by ending
  the suite name with a slash and omitting the list of components.

- **package source** or **source** — A repository represented or able to be
  represented by a valid `sources.list` entry, i.e., an archive+suite+component
  triple (for standard repositories) or archive+suite pair (for flat
  repositories).  Not to be confused with "source package" (a type of Debian
  package).

- **repository** — An organized collection of Debian packages, installer
  packages, and/or source packages available for download & installation by APT
    - Exactly what "level" of the repository structure this term is meant to
      refer to (Archive?  Package source?) is unclear elsewhere and will be
      similarly (and deliberately) vague here.

- **standard repository** — A normal non-flat repository with three levels
  (archive, suite, and component)

- **suite** — The second level of a repository, also known as the
  "distribution" (or "release"?).  This is the second field in a `sources.list`
  entry after the options.  Suites are typically named after the codename or
  archive/suite name of the OS release that they correspond to (e.g., "stable",
  "jessie", or "xenial"), possibly with "-updates", "-backports", or
  "-security" appended.

<!-- Mention the criteria by which suites are normally split up? -->

<!-- TO ADD:
base archive?
base archive URI?

index file? (includes Packages and Sources files)

distribution/distro?
release?
codename?
archive/suite name?
-->


Layout of a Standard Repository
===============================

<!-- Add notes on:
* file compression
* index file contents
* placement of Contents
* contents of Contents
* acquiring by hash
* Release files in binary-$ARCH/ and sources/ directories
* changelogs?
-->

- `$ARCHIVE/`
    - `dists/`
        - `$SUITE/`

            - `Release` — lists index files (relative to Release's location)
              and their hashes
            - `Release.gpg` — detached PGP signature for the `Release` file
              signed by a key trusted by APT
            - `InRelease` — a newer alternative to `Release` and `Release.gpg`
              that combines the two into a single cleartext signature file

            - `$COMPONENT/`

                - `Contents-$SARCH.gz` — lists which files are found in which
                  packages
                    - `$SARCH` may be either an architecture name or "`source`"
                    - Older repositories place this directly under `$SUITE/`
                      instead
                - `Contents-udeb-$SARCH.gz`

                - `binary-$ARCH/`
                    - `Packages` — binary package index
                        - lists files relative to `$ARCHIVE`
                        - contains sequences of binary package control stanzas
                          with added "Filename" and "Size" (et alii) fields
                        - may also include packages for architecture `all`
                          "depending on the value of the Architectures field in
                          the Release file"

                - `source/`
                    - `Sources` — source index
                        - lists files relative to `$ARCHIVE`
                        - contains sequences of source package control stanzas
                          with "Source" renamed to "Package" and with added
                          "Directory" (et alii) field

                - `debian-installer/` — Debian packages for the installer
                  ("udebs").  These are not covered here.
                    - `binary-$ARCH/`
                        - `Packages`

                - `i18n/`
                    - `Index` — lists SHA1s of files in this directory
                        - Not present in all APT versions; see below
                    - `Translation-$LANG.bz2` — descriptions in $LANG
                        - The Debian Wiki says that these are only to be
                          compressed with Bzip2, but some major sources
                          (including PPAs and the official Xenial repo)
                          compress them with Gzip and XZ instead.

Version Differences
-------------------

<!-- Release vs. InRelease -->
<!-- Contents location -->
<!-- Acquire-by-hash -->
<!-- No-Support-for-Architecture-all -->

- Instead of listing `Translation-$LANG.bz2` files in a separate `i18n/Index`
  file, newer versions <!-- Which ones? --> of APT list them in the suite's
  `Release` file.  Some repositories thus no longer include `i18n/Index` files,
  while others list `Translation-$LANG.bz2` files in both locations for maximum
  compatibility.
    - All `i18n/Index` files that I have encountered contain only SHA1 hashes,
      while `Release` files that list translation files contain hashes in other
      algorithms as well.


Layout of a Flat Repository
===========================

Flat repositories are not divided up into components, and their packages are
not divided up by architecture.  Instead, all of the packages in a flat
repository are listed together in a single `Packages` file, and likewise for
the source packages.

    $ARCHIVE/
    └── $SUITE/
        ├── Release
        ├── Release.gpg
        ├── InRelease
        ├── Packages
        └── Sources

Flat repositories do not support `Contents` files.  A note in the Debian Wiki
states that there is support for translation files in flat repositories but
does not elaborate.


Files
=====

`Release` and `InRelease`
-------------------------
Every suite contains at its root a PGP-signed `Release` and/or `InRelease` file
listing the names, sizes, and hashes of the other files in the suite.  The two
file types differ in how their PGP signatures are stored: the older `Release`
files are accompanied by a detached signature file named `Release.gpg`, while
the newer `InRelease` files combine the content and signature into a single
cleartext signature file.  The public key(s) used to sign a repository's
Release files must be imported into a user's APT instance (usually using
`apt-key(1)`) in order for APT to download packages from the repository.

<!-- Are Release.gpg files required to be ASCII-armored? -->

The contents of a `Release` or `InRelease` file take the form of a
single-paragraph Debian control file; recognized fields include:

- `Acquire-By-Hash`

- `Architectures`

- `ButAutomaticUpgrades`

- `Codename`

- `Components`

- `Date` — the date & time in UTC at which the `Release`/`InRelease` file was
  created, using the same format as the `Date` field in `.changes` files.  A
  valid value for this field can be generated with the command `date -R -u`.

- `Description`

- `Label`

- `MD5Sum`, `SHA1`, `SHA256`, etc.

- `No-Support-for-Architecture-all`

- `NotAutomatic`

- `Origin`

- `Signed-By`

- `Suite`

- `Valid-Until` — the date & time in UTC at which the `Release`/`InRelease`
  file should be considered "expired" by APT clients, using the same format as
  the `Date` field in `.changes` files.  A valid value for this field can be
  generated with the command `date -R -u`.

- `Version`


<!--
Packages
Sources
Contents
i18n/Index ?
Translation-$LANG
-->


References and Further Reading
==============================
- [`apt-ftparchive(1)`](http://manpages.ubuntu.com/manpages/xenial/en/man1/apt-ftparchive.1.html)

- [APT Git repository](https://anonscm.debian.org/cgit/apt/apt.git/tree/)

- [Debian Policy Manual](https://www.debian.org/doc/debian-policy/), Chapter 5,
  ["Control files and their
  fields"](https://www.debian.org/doc/debian-policy/ch-controlfields.html)

- [Debian Reference](https://www.debian.org/doc/manuals/debian-reference/),
  §2.5, ["Debian package management
  internals"](https://www.debian.org/doc/manuals/debian-reference/ch02.en.html#_debian_package_management_internals)

- [RepositoryFormat on the Debian Wiki](https://wiki.debian.org/RepositoryFormat)

- [`sources.list(5)`](http://manpages.ubuntu.com/manpages/xenial/en/man5/sources.list.5.html)

<!-- https://www.debian.org/doc/manuals/debian-handbook/apt.en.html -->

<!-- Links at the bottom of https://wiki.debian.org/DebianRepository ? -->
