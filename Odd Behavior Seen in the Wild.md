- It is possible for a component name to contain slashes, and even for the
  leading directory name of such a component to be the same as the suite!
  Example:

        deb http://packages.couchbase.com/ubuntu trusty trusty/main

- Just because a `Release` file lists an architecture and files specific to
  that architecture doesn't mean the server it's on actually provides those
  files, as some suites are distributed in such a way that different
  architectures are provided for by different mirrors.  See, for example, the
  lists of architectures for each Debian mirror at
  <http://ftp.us.debian.org/debian/README.mirrors.txt>.

- Some suites that have only one component (specifically, Chef's) name the
  "Components" field in their Release files "Component".

- Some flat repositories (specifically, rstudio.com's) nevertheless have
  "Components: main" fields in their Release files.

- You can't always trust the "Origin" and "Label" fields in a Release file to
  reflect the organization providing the packages; for example, in Chef's
  repositories, these fields both read "Artifactory".

- Some `i18n/` directories (the official `trusty main` one, at least) contain
  Translation files in BZ2, Gzip, and uncompressed form yet only list the BZ2
  files in their `Index`.
