`Contents-$SARCH`
=================
<!-- also Contents-udeb-$SARCH -->

TODO

- `$SARCH` may be either an architecture name or "`source`"
- Older repositories place this directly under `$SUITE/` instead
- usually Gzipped?


`i18n/Index`
============
TODO

<!--
lists SHA1s of files in this directory
    - Not present in all APT versions; see Version Differences
-->

`Packages`
==========
TODO

- lists files relative to `$ARCHIVE`
- contains sequences of binary package control stanzas with added "Filename"
  and "Size" (et alii) fields
- may also include packages for architecture `all` "depending on the value of
  the Architectures field in the Release file"



`Release` and `InRelease`
=========================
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
<!-- list index files (relative to Release's location) and their hashes -->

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


`Sources`
=========
TODO

- lists files relative to `$ARCHIVE`
- contains sequences of source package control stanzas with "Source" renamed to
  "Package" and with added "Directory" (et alii) field


`Translation-$LANG`
===================
TODO

- The Debian Wiki says that these are only to be compressed with Bzip2, but
  some major sources (including PPAs and the official Xenial repo) compress
  them with Gzip and XZ instead.
