
### [Listener] vivaldi.runtimePrivate.onProfilesUpdated



### vivaldi.runtimePrivate.closeActiveProfile()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.runtimePrivate.closeGuestSession()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.runtimePrivate.createProfile()
Type | Argument | Notes
---|---|---
`string`|name|
`string`|avatarUrl|
`boolean`|createDesktopIcon|
`function`|callback|


### vivaldi.runtimePrivate.deleteProfile()
Type | Argument | Notes
---|---|---
`string`|profilePath|
`function`|callback|


### vivaldi.runtimePrivate.exit()
Quits Vivaldi


### vivaldi.runtimePrivate.getAllFeatureFlags()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.runtimePrivate.getProfileDefaults()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.runtimePrivate.getProfileStatistics()
Type | Argument | Notes
---|---|---
`string`|profilePath|
`function`|callback|


### vivaldi.runtimePrivate.getUserProfileImages()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.runtimePrivate.getUserProfiles()
Type | Argument | Notes
---|---|---
`integer`|avatarWidth|
`integer`|avatarHeight|
`function`|callback|


### vivaldi.runtimePrivate.hasDesktopShortcut()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.runtimePrivate.hasGuestSession()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.runtimePrivate.isGuestSession()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.runtimePrivate.openNamedProfile()
Type | Argument | Notes
---|---|---
`string`|profilePath|
`function`|callback|


### vivaldi.runtimePrivate.openProfileSelectionWindow()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.runtimePrivate.setFeatureEnabled()
Type | Argument | Notes
---|---|---
`string`|featureName|
`boolean`|enable|
`function`|callback|


### vivaldi.runtimePrivate.switchToGuestSession()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.runtimePrivate.updateActiveProfile()
Type | Argument | Notes
---|---|---
`string`|name|
`integer`|avatarIndex|
`boolean`|createDesktopIcon|*(Optional)*
`function`|callback|
