A mildly curated list of ideas in no particular order, for now.

Ideas on this page should be marked when they are being worked on, and removed some time around release.

## Regular ideas

- Add to the PSP Tracer menu a 'Terminate my tracer session' action, for those rare situations it's running without a window (save you a trip to Admin Studio)
- Change the right-click action on the 'Recents' items to a menu and add the 'share rule' items (it's currently opening the rule by name)
- When naming a new test case, offer the option to give it a randomly generated name. Conceptually, the ID of a TC has no purpose as there's no reuse - all the information should be in the label. Anything to reduce the any burden on a developer.
    - we can also allow for this in the 'TC autonaming' configuration, e.g. it can be `TC_DT_HappyPath_d889efh84h`
- Add a button to create the `RunRecordPrimaryPage` test (or the name of the test page) setup page based on the primary page of the RUT. Personally, I hand-craft the data for all my TCs and I've gotten too good at typing `RunRecordPrimaryPage` over the years
    - Could also be done as a popup to allow user to modify the class before creating (e.g. if want to use subclass of RUT class)
    - Could also be added as an action next to the page assertion to create the page + class specified in that assertion group
- Restore/Enable the feature to allow optimisation of an arbitrary property. The current wizard has a hidden step controlled by a toggle and parameter you can't actually get to. We want to re-enable it so you can use that part of the wizard to optimise a property that's higher in your class hierarchy without needing to copy it into your class first (temporarily)
    - `PegaAccel-Task-OptimizeProperty`
    - `rulename:Rule-Navigation RULE-OBJ-PROPERTY!PZRULEFORMTOOLBARMENU`
    - The trick here is that the When rule which displays the optional step (`pzCheckValuesForPropertyOptimization`) should only display once for that wizard run. And we want to minimise the rules that are overridden to support this
- Add to Data page rule form the 'pass parameter page' indicators like those added for in DTs and Activities
    - Perhaps only do the most common source types: DT, Activity, RD, and their mapping DTs as there's just so many...
    - Or even try embedding the whole parameter form (need a replacement for the parameter validation on the FA, though)
- Action in branch landing page to set the owner of a branch (with quick action to set to self). May be useful if a branch is reused but metadata wasn't reset
- When creating a Branch review, offer suggestions based on past reviews or default a reviewer(s) (based on config). If it's always the LSA...why make the user have to manually enter it every time?
    - Could lookup work parties (assuming that's where reviewers are) of the review WOs create by the current user and suggest the last X uniques
    - Allow config of one or more via config set, user ID CSV
- Add to Dev Studio tracer menu a submenu of sessions to remote trace (save jumping to Admin Studio). Don't forget about privileges
    - is remarkably tricky to find the right rule to call to get the list of requestors on all nodes
- Add to the branch landing page an editable metadata section - e.g. notes, URLs
- Add an 'expression editor/tester' button to a Dev Studio toolbar as a sort of 'Pega REPL' we can invoke anywhere
- When checking in a rule, and you're using work items, present a list of recent work items you can click on to populate the field instead of typing or using the default work item in Dev Studio
    - Would need a source for 'recent' work items for the user. Investigate if this exists, otherwise create it as concrete under the PSP class
    - Would need to be opt-in as not sure how widespread Agile Studio usage is
- A little indicator on an RF for relevant rules to show they're relevant
    - Right-click menu to remove, manage relevant records for the class
- Enhance right-click on rules in App Explorer, effectively add the relevant actions from the rule form header
- Add a control/action/something to quickly view the 'code' in an expression field that's wider than the control
- Now we have Pulse in a branch, we can generate a Pulse comment of the rules merged. This may be useful if we reuse branches. Often asking myself 'what was merged earlier'.
    - Perhaps there's another way we can solve this...a merge branch data class or some description. Better than formatted text in a Pulse message. Could evolve into a proper 'commit history' over the application's history. Also capture a 'commit' history for that merge. This is somewhat obviated by DM - idea needs a bit more development
    - Would need to also work for Deployment Manager/Custom Task

## Minor/UI

- Remove focusability/taborder from some UI elements in Dev Studio that don't need focus (e.g. the label in run Data Page parameter label)
    - Likely involves changing some codegen
- Change rule ID edit from FA to input text so it's a simple tab press from label to edit. Need to investigate why it was in a FA to begin with.
- The new previous check-in UI messages UI needs a bit of a clean up. Perhaps an RDL instead of table to reduce UI business
- Investigate delaying the 'auto-open sidebar' action to occur only when the tab is visible, to prevent rendering issues

## Meta

- Add a post-installation message to the component import
    - remind user to update component ruleset version (if relevant)
        - Or do it automatically during post-install
        - Also add the same message in the Home widget
    - remind user that if they've changed the default configuration to reset them
- Add a utility to copy the current app's configuration set over the component's (default) config set

## Big ideas

### Better compare for rules and data instances

Rules that badly need proper compare:

- Sections (not Views)

Technical notes:
- explore how the OOTB compare function works and why it's insufficient for complex blobs such as for Sections.
- option: convert the rule to XML, sort

### Comprehensive review 'view' for rules

Rules need a simple 'one view' view that shows everything about the rule without need to click into other tabs, or to reveal popups that have more configurations. This would be very powerful for a) understanding (a.k.a. grokking) the rule quickly, b) reviewing changes to a rule you might already have familiarity with, which is also useful for comparing two rules

For example:

- Activity: all loop/when/jump configurations visible, all step configurations open, parameters/local variables visible
- Data transform: all steps expanded, with data transform mappings shown, parameters visible

All rules except those with complex editors (Section, Flow/Data flow, etc.) should be suitable for this. Even for sections/flows, we can possibly do a partial version by do a 'one view' of the config screens for the flow item, or the control, etc.

### Side-by-side view

A new landing page/popup that allows us to show two rules side by side?

### (Team) Rule Library

A new 'Library' feature that acts as a 'relevant rules' but for a development team. Relevant rules are targeted at specific use citizen use cases, but there's no equivalent for developers/SAs.

But why not use 'Favorites'? Because
- It's a flat list with little organisation
- No description on why it should be used
- Can't use your own favourites and 'Access group' favourites side by side - clunky to switch between

How I see this feature:
- Behaves like 'Favorites' but enhanced
    - Can also think of it as a wiki page but integrated into Dev Studio
- Add any rule to Library, with a description, category, tags
    - Description can include expression snippets, for example
- The Library landing page/popup 
    - can be used to organise the rules
    - List all the rules, organised by category, or rule type
    - Click on the rule to open it
- Library can also be simple snippets
- Accessed by clicking on a new menu in the Dev Studio toolbar
    - Opens in a popover, where you can search for a rule or snippet
- Can also be permanently opened into a popup window

Technical notes:
- Don't think we can reuse the relevant rules layer for storage, app-relevant filtering
- Might want to reuse Favourites somehow, even as a blob it's ok
- Link to Access Group, with ability to copy Library to another AG
- Also have a 'personal' section

## Backburner

- Dev Studio tab management: close other tabs/tabs to the right, tab reordering (submitted by Stafford)
    - This isn't possible using Pega menus as we can't attach actions to the tabs. An alternative is to create a visually identical right-click menu in JS/CSS
    - Closing the tabs with JS is achievable
    - Re-ordering might be possible. There's a data page that keeps the tab data. Then we need to add some JS to create the drag and drop.
    - Parking this item as it's gonna need a bit more non-native Pega build than I like. I'd like to add it if it were simpler to do so