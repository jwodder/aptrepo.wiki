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
