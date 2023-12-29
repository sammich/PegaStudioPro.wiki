Collection of design/development guidelines I've been following. Some of these came later in development so it might not be applied throughout (yet).

- New global classes should go under `PegaStudioPro`
- All new rules not under `PegaStudioPro` class must be prefixed with `PSP_`. Includes classless rules (e.g. instances and controls)
- The component should not introduce metadata into packaged code
- The component **must not** modify any runtime rules (e.g. Process Engine etc.)
- Consider if a rule should be overridden or copied
    - Where else is it used? 
    - Confirm that it doesn't affect the other consumers
    - Would it be simpler to make a 'PSP' copy, and refer to it from our modified calling rule?
    - For example, the branch landing page rules table is populated from an activity and report that's also called from a number of other rules. Our additions could have side effects for those rules, one of which is a slightly increased execution time due to the extra join on the RD. It was refactored to make a 'carbon copy' or PSP copy of the rules and leave the OOTB rules untouched (after withdrawing)

## Testing

- a

## When overriding an OOTB rule

- Fill out the 'Modding notes' in the side bar
- Fill out the 'copied from version'. Get the value from the modified sibling popup

If making a PSP copy of the rule, the above should also be followed.

## Meta

- All development of the component must be done using the 'PSP Dev' application. It provides supporting rules to support the component's development

## Verifying overrides

When an OOTB rule is being overridden, we should check all PSP's supported platform versions to ensure they work correctly there.

- The lowest version we support is 8.6.0 (technically .3)
- If we check siblings for the override rule, and the ruleset version of the original rule is `08-06-01` or earlier, it is generally only necessary to fully test on the current platform version, and pre-release regression testing on all supported versions

## Creating the override

- If the rule version is from e.g. `08-08-01` or earlier, we should go into a system of the next earliest version and override that copy, too
    - For example, on Infinity 23 (8.23.0), rule ABC has a version on `08-08-02` (8.8.1), we should log onto a system running 8.8.1 or `8.7.6` to determine what the next earliest version of that rule is
    - If rule ABC, on `8.8.1`, indicates that it has copy of the rule originally from `08-07-04` (8.7.3) then we should also go to the latest supported minor version and override it from there
    - Repeat until we get a copy that's sourced from `08-06-01` or the lowest supported patch version (e.g. `08-06-04`, 8.6.3)
    - By the end of it we might have these copies of rule ABC for the component:
        - 08-08-02
        - 08-07-04
        - 08-07-01
        - 08-03-01