Internal utilities and internal details

## Utilities

- `PSP_DeleteWithdrawnPSPRules` deletes only withdrawn PSP rules. PSP ships with withdrawn rules (including earlier rule versions) (not deleting them) so that anyone skipping a component release won't have un-withdrawn rules. So run this utility if you really feel the need for cleanliness
- `PSP_DeleteAllPSPRules` will delete all PSP component rules, if you want a clean(ish) slate to reinstall PSP. Uses Java API to delete rules directly from the DB, ignoring ruleset locking
   - Also this allows you to easily rollback to an earlier version of PSP if a release went wrong
- `PegaStudioPro-UI-StudioAdmin ResetComponentConfig` is accessible from the PSP Settings LP but you can run it manually if you want to restore your PSP config to the OOTB state

## Internal bits

Stay tuned.