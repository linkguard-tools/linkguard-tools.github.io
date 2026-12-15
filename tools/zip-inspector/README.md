# ZIP inspector (free browser tool)

Drop a ZIP and the page reads its central directory: names without the UTF-8 flag
(the reason Japanese names turn to garbage on Windows), junk such as `__MACOSX`
and `.DS_Store`, key files like `.env` and `*.pem`, nested archives, duplicate
names and CRC damage. Nothing is uploaded — the file is read in the page.

Paid companion: PackSeal builds the corrected ZIP (manifest, checksums, report).
https://linkguard.booth.pm/items/9402045
