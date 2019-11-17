
### [Listener] vivaldi.utilities.onRazerChromaReady



### [Listener] vivaldi.utilities.onDownloadManagerReady



### [Listener] vivaldi.utilities.onPasswordIconStatusChanged



### [Listener] vivaldi.utilities.onResume



### [Listener] vivaldi.utilities.onSuspend



### [Listener] vivaldi.utilities.onSharedDataUpdated



### [Listener] vivaldi.utilities.onScroll



### vivaldi.utilities.canShowWelcomePage()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.utilities.canShowWhatsNewPage()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.utilities.clearAllRecentlyClosedSessions()
Unknown arguments


### vivaldi.utilities.getBlockThirdPartyCookies()
Type | Argument | Notes
---|---|---
`function`|blockThirdParty|


### vivaldi.utilities.getDefaultContentSettings()
Type | Argument | Notes
---|---|---
`string`|contentSetting|
`function`|callback|


### vivaldi.utilities.getLanguage()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.utilities.getSelectedText()
Type | Argument | Notes
---|---|---
`integer`|tabId|
`function`|callback|


### vivaldi.utilities.getSharedData()
Type | Argument | Notes
---|---|---
`utilities.SharedDataValue`|keyValuePair|
`function`|callback|*(Optional)*


### vivaldi.utilities.getStartupAction()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.utilities.getSystemDateFormat()
Unknown arguments


### vivaldi.utilities.getUniqueUserId()
Type | Argument | Notes
---|---|---
`string`|legacyUserId|
`function`|callback|


### vivaldi.utilities.getVersion()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.utilities.isDownloadManagerReady()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.utilities.isRazerChromaAvailable()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.utilities.isRazerChromaReady()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.utilities.isTabInLastSession()
Type | Argument | Notes
---|---|---
`integer`|tabId|
`function`|callback|


### vivaldi.utilities.isUrlValid()
Type | Argument | Notes
---|---|---
`string`|url|
`function`|callback|


### vivaldi.utilities.isVivaldiDefaultBrowser()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.utilities.launchNetworkSettings()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.utilities.openPage()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.utilities.openTaskManager()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.utilities.print()
Type | Argument | Notes
---|---|---
`integer`|tabId|


### vivaldi.utilities.savePage()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.utilities.selectFile()
Type | Argument | Notes
---|---|---
`array`|accepts|*(Optional)*
`string`|title|*(Optional)*
`utilities.SelectFileDialogType`|type|
`function`|callback|


### vivaldi.utilities.selectLocalImage()
Type | Argument | Notes
---|---|---
`object` (`utilities.SelectLocalImageParams`)|params|Must have property `title` (title of the dialog window), and exactly one of `preferencePath` (path to a preference from `vivaldi.prefs`; that pref must contain URL data) and `thumbnailBookmarkId` (ID of bookmark the image should be assigned to), all of type `string`.
`function`|callback|*(Optional)* Takes one parameter: (`boolean`) if the image was chosen (or the dialog was closed without choosing one).

Opens system file chooser dialog to select an image (thumbnail for a bookmark or any image set in `vivaldi.prefs`) and assigns URL to it to the bookmark or pref (if successful).


### vivaldi.utilities.setBlockThirdPartyCookies()
Type | Argument | Notes
---|---|---
`boolean`|block3rdParty|
`function`|callback|


### vivaldi.utilities.setDefaultContentSettings()
Type | Argument | Notes
---|---|---
`string`|contentSetting|
`string`|value|
`function`|callback|


### vivaldi.utilities.setDialogPosition()
Type | Argument | Notes
---|---|---
`utilities.DialogName`|dialogName|
`integer`|windowId|
`object`|position|
`utilities.FlowDirection`|flowDirection|
`function`|callback|


### vivaldi.utilities.setLanguage()
Type | Argument | Notes
---|---|---
`string`|locale|
`function`|callback|


### vivaldi.utilities.setRazerChromaColor()
Type | Argument | Notes
---|---|---
`array`|colors|
`function`|callback|


### vivaldi.utilities.setSharedData()
Type | Argument | Notes
---|---|---
`utilities.SharedDataValue`|keyValuePair|
`function`|callback|*(Optional)*


### vivaldi.utilities.setStartupAction()
Type | Argument | Notes
---|---|---
`string`|startup|
`array`|urls|
`function`|callback|


### vivaldi.utilities.setVivaldiAsDefaultBrowser()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.utilities.showPasswordDialog()
Invokes OS Password Authenticator


### [Enum] vivaldi.utilities.DialogName
Value | Notes
---|---
`CHROMECAST`|
`PASSWORD`|


### [Enum] vivaldi.utilities.FlowDirection
Value | Notes
---|---
`DOWN`|
`UP`|


### [Enum] vivaldi.utilities.SelectFileDialogType
Value | Notes
---|---
`FILE`|
`FOLDER`|
