Issues identified that have not been addressed at the time of release.

## 2024-01

- In some rule types, the sidebar overlaps the rule header, covering up some buttons. Please report them
- The 'Terminate tracer' action may not always report the correct outcome in the alert box, and may not always work (platform issue). But it does work some of the time...
- There is some UI jankiness with the report viewer and the instance viewer

## 2023-12

- Auto-saving of a session's tabs doesn't work for some tab types (e.g. Ruleset rule list)
- Changing the availability of a rule updates the header colour immediately but doesn't revert after cancelling. This is just a visual issue. Likely caused by underlying platform bug not triggering the refresh condition
- When updating the ruleset for a rule in a branch, the ruleset isn't shown until a later refresh
- When updating the ruleset for a rule in a branch, after saving, the system shows a conflict guardrail warning for itself. This is harmless and resolves itself when you check it in