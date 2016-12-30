The terminology for the parts of an APT repository and related constructs
varies from source to source, with many terms having multiple meanings between
sources (and sometimes multiple meanings within the same source!).  This
project has decided to use the following terminology for describing APT
repositories:

archive
   The top level of a repository, also known as the "URI," identified by a URI.
   This is the first field in a ``sources.list`` entry after the options.

component
   The third level of a repository, also known as the "section" or "area."
   This is the third and following fields in a ``sources.list`` entry after the
   options.  Common component names include "main", "contrib", "non-free",
   "universe", "multiverse", and "restricted".

.. todo::

    Mention the criteria by which components are normally split up

flat repository
   A repository with only two levels (archive and suite).  Flat repositories
   are identified as such in ``sources.list`` entries by ending the suite name
   with a slash and omitting the list of components.

(package) source
   A repository represented or able to be represented by a valid
   ``sources.list`` entry, i.e., an archive+suite+component triple (for
   standard repositories) or archive+suite pair (for flat repositories).  Not
   to be confused with "source package" (a type of Debian package).

repository
   An organized collection of Debian packages, installer packages, and/or
   source packages available for download & installation by APT

   - Exactly what "level" of the repository structure this term is meant to
     refer to (Archive?  Package source?) is unclear elsewhere and will be
     similarly (and deliberately) vague here.

standard repository
   A normal non-flat repository with three levels (archive, suite, and
   component)

suite
   The second level of a repository, also known as the "distribution" (or
   "release"?).  This is the second field in a ``sources.list`` entry after the
   options.  Suites are typically named after the codename or archive/suite
   name of the OS release that they correspond to (e.g., "stable", "jessie", or
   "xenial"), possibly with "-updates", "-backports", or "-security" appended.

.. todo::

    Mention the criteria by which suites are normally split up?


.. todo::

    TO ADD:

    base archive?
    base archive URI?

    index file? (includes Packages and Sources files)

    distribution/distro?
    release?
    codename?
    archive/suite name?
