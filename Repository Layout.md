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

<!-- $COMPONENT/ subdirectories seen in official Ubuntu repos:
 * dist-upgrader-all/
 * installer-$ARCH/
 * uefi/
 * dep11/
-->

<pre>
$ARCHIVE/
└── dists/
    └── $SUITE/
        ├── <a href="Files#release-and-inrelease">Release</a> — list of files and their hashes
        ├── <a href="Files#release-and-inrelease">Release.gpg</a> — detached PGP signature for Release
        ├── <a href="Files#release-and-inrelease">InRelease</a> — cleartext signature replacement for Release and Release.gpg
        └── $COMPONENT/
            ├── <a href="Files#contents-sarch">Contents-$SARCH.gz</a> — lists which files are found in which packages
            ├── <a href="Files#contents-sarch">Contents-udeb-$SARCH.gz</a>
            ├── binary-$ARCH/
            │   └── <a href="Files#packages">Packages</a> — index of available .deb packages for $ARCH
            ├── source/
            │   └── <a href="Files#sources">Sources</a> — index of available source packages
            ├── debian-installer/ — Debian packages for the installer ("udebs")
            │   └── binary-$ARCH/
            │       └── Packages
            └── i18n/
                ├── <a href="Files#i18nindex">Index</a>
                └── <a href="Files#translation-lang">Translation-$LANG.bz2</a> — package descriptions in different languages
</pre>


Layout of a Flat Repository
===========================

Flat repositories are not divided up into components, and their packages are
not divided up by architecture.  Instead, all of the packages in a flat
repository are listed together in a single `Packages` file, and likewise for
the source packages.

    $ARCHIVE/
    └── $SUITE/
        ├── <a href="Files#release-and-inrelease">Release</a> — list of files and their hashes
        ├── <a href="Files#release-and-inrelease">Release.gpg</a> — detached PGP signature for Release
        ├── <a href="Files#release-and-inrelease">InRelease</a> — cleartext signature replacement for Release and Release.gpg
        ├── <a href="Files#packages">Packages</a> — index of available .deb packages for $ARCH
        └── <a href="Files#sources">Sources</a> — index of available source packages

Flat repositories do not support `Contents` files.  A note in the Debian Wiki
states that there is support for translation files in flat repositories but
does not elaborate.
