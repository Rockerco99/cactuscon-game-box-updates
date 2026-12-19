# Game Box badge updates

Compiled game files for the CactusCon Game Box badges, published by
`tools/build_update.py` in the (private) source repo. Badges download them with
Settings > Cloud update.

`signed.txt` is signed: badges only install an update whose signature matches their
secret key, and every file must match its SHA-256. Changing these files does nothing.
