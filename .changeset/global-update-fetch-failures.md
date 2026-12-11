---
'skills': patch
---

`skills update -g` and `skills check -g` now count a source that cannot be fetched or read as a failure and exit with 1, instead of printing `All global skills are up to date` and exiting with 0. Well-known sources that cannot be checked are counted as failures in both scopes.
