A mildly curated list of ideas in rough order

## The ideas

- Add to Data page rule form the 'pass parameter page' indicators like in DTs and Activities
- Restore/Enable the feature to allow optimisation of an arbitrary property. The current wizard has a hidden step controlled by a toggle and parameter you can't actually get to. We want to re-enable it so you can use that part of the wizard to optimise a property that's higher in your class hierarchy without needing to copy it into your class first (temporarily)
- Add to the tracer menu a 'Terminate my tracer session' action, for those rare situations it's running without a window (save you a trip to Admin Studio)
- Add an control/action/something to quickly view the 'code' in an expression field that's wider than the control
- A 'read only' preview (like Activity) for data transforms
- When checking in a rule, and you're using work items, present a list of recent work items you can click on to populate the field instead of typing or using the default work item in Dev Studio
- Change the right-click action on the 'Recents' items to a menu and add the 'share rule' items
- A little indicator for relevant rules to show they're relevant
- Action in branch landing page to set the owner of a branch. May be useful if a branch is reused but metadata isn't reset
- When creating a branch review, offer suggestions or default a reviewer(s). If it's always the LSA...why make the user have to manually enter it every time?
- When naming a new test case, offer the option to give it a randomly generated name. Conceptually, the ID of a TC has no purpose as there's no reuse - all the information should be in the label.
    - we can also allow for this in the 'TC autonaming' configuration, e.g. it can be `TC_DT_HappyPath_d889efh84h`

## Minor/UI

- Remove focusability/taborder from some UI elements in Dev Studio that don't need focus (e.g. the label in run Data Page parameter label)

## Meta

- Add a post-installation message to the component import to remind user to update component ruleset version (only if relevant). Alternatively, do it automatically post-install