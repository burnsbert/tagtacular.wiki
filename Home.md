Tagtacular.js is an open source tag management library released under the Mozilla Public License, Version 2.0. The goals of this project are:

1. very easy to setup with default behavior
2. very flexible customization options using hooks and callbacks
3. minimal requirements and minimal assumptions about your technology stack and architecture

### Configuring Tagtacular ###

Tagtacular can be passed a configuration object on startup. Here are the options with their defaults:

| Setting                        | Default                            | Description    |
| ------------------------------ | ---------------------------------- | -------------- |
| commitAddTag                   | doNothing                          | callback to be called when a tag is successfully added, in many cases this should be an ajax call to actually add the tag on the backend |
| commitRemoveTag                | doNothing                          | callback to be called when a tag is successfully removed, in many cases this should be an ajax call to actually remove the tag on the backend |
| configAddOnSwitch              | true                               | If true  on switching from edit to view mode we attempt to add a tag if there is text in the input. |
| configAddButtonText            | 'Add'                              | The text to be displayed in the add button |
| configAllowedToEdit            | true                               | If false, we enforce view mode and prevent switching to edit mode (and hide the switch to edit mode botton) |
| configAllowedToDefineNewTag    | true                               | NOT YET IMPLEMENTED - false will restrict the user from adding arbitrary tags not yet in the system tags list |
| configAutocomplete             | true                               | does the tag input have an autocomplete? |
| configAutocompletePrune        | true                               | true signifies autocomplete should only show you system tags not yet on the entity, false means show all tags in autocomplete |
| configCaseInsensitive          | true                               | are tags case insensitive for the purposes of checking for a dupe and sorting? |
| configDeleteSymbol             | 'X'                                | html for the thing to click for deleting a tag in edit mode |
| configDelimiters               | [13 44]                            | key codes that will signify add tag, comma and enter keys by default |
| configMinimumTagLength         | 1                                  | minimum legal tag length |
| configMaximumTagLength         | 32                                 | maximum legal tag length |
| configShowAddButton            | true                               |                |
| configShowSwitchButton         | true                               |                |
| configSortTags                 | true                               |                |
| configStartingMode             | 'edit'                             |                |
| configSwitchButtonTextInEdit   | 'Done'                             |                |
| configSwitchButtonTextInView   | 'Edit'                             |                |
| configTagSeperator             | ''                                 |                |
| dataEntityTags                 | []                                 |                |
| dataSystemTags                 | []                                 |                |
| getLayoutHtml                  | defaultGetLayoutHtml               |                |
| getTagHtml                     | defaultGetTagHtml                  |                |
| flashFailure                   | defaultFlashFailure                |                |
| flashWarning                   | defaultFlashWarning                |                |
| flashSuccess                   | doNothing                          |                |
| messageAddTagSuccess           | 'tag added'                        |                |
| messageAddTagAlreadyExists     | 'tag is already assigned'          |                |
| messageRemoveTagSuccess        | 'tag removed'                      |                |
| postDrawEditTray               | doNothing                          |                |
| postDrawTagList                | doNothing                          |                |
| postSwitchLayout               | doNothing                          |                |
| sort                           | caseInsensitiveSort                |                |
| validate                       | defaultValidate                    |                |
 