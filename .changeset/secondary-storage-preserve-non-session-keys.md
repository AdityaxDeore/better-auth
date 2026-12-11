---
"better-auth": patch
---

Deleting sessions now preserves unrelated entries in shared `secondaryStorage`, including two-factor verification markers and attempt counters.

Users with ISO timestamp IDs may need to sign in again if their storage adapter converted an existing session's user ID to a `Date` and discarded the original string.
