- It is possible for a component name to contain slashes, and even for the
  leading path component of such a component name to be the same as the suite!
  Example:

        deb http://packages.couchbase.com/ubuntu trusty trusty/main

- A mirror need not contain files for all of the architectures listed in its
  Release file; cf. the lists of architectures for each mirror at
  <http://ftp.us.debian.org/debian/README.mirrors.txt>

- Some suites that have only one component (specifically, Chef's) name the
  "Components" field in their Release files "Component".

- Some flat repositories (specifically, rstudio.com's) nevertheless have
  "Components: main" fields in their Release files.

- You can't always trust the "Origin" and "Label" fields in a Release file to
  reflect the organization providing the packages; for example, in Chef's
  repositories, these fields both read "Artifactory".
