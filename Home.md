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
| configAddButtonText            | 'Add'                              |                |
| configAllowedToEdit            | true                               |                |
| configAllowedToDefineNewTag    | true                               |                |
| configAutocomplete             | true                               |                |
| configAutocompletePrune        | true                               |                |
| configCaseInsensitive          | true                               |                |
| configDeleteSymbol             | 'X'                                |                |
| configDelimiters               | [13 44]                            |                |
| configMinimumTagLength         | 1                                  |                |
| configMaximumTagLength         | 32                                 |                |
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
 