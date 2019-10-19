
### [Listener] vivaldi.sync.onCycleCompleted



### [Listener] vivaldi.sync.onEngineStateChanged



### vivaldi.sync.clearData()
Unknown arguments


### vivaldi.sync.getDefaultSessionName()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.sync.getEngineState()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.sync.getLastCycleState()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.sync.notificationReceived()
Type | Argument | Notes
---|---|---
`string`|client_id|
`string`|notification_type|
`string`|version|


### vivaldi.sync.setEncryptionPassword()
Type | Argument | Notes
---|---|---
`string`|password|*(Optional)*
`function`|callback|


### vivaldi.sync.setTypes()
Type | Argument | Notes
---|---|---
`boolean`|syncEverything|
`array`|types|


### vivaldi.sync.setupComplete()
Unknown arguments


### vivaldi.sync.start()
Unknown arguments


### vivaldi.sync.stop()
Unknown arguments


### vivaldi.sync.updateNotificationClientStatus()
Type | Argument | Notes
---|---|---
`sync.SyncNotificationClientStatus`|status|


### [Enum] vivaldi.sync.ClientAction
Value | Notes
---|---
`DISABLE_SYNC_ON_CLIENT`|
`RESET_LOCAL_SYNC_DATA`|
`STOP_SYNC_FOR_DISABLED_ACCOUNT`|
`UNKNOWN`|
`UPGRADE_CLIENT`|


### [Enum] vivaldi.sync.DataType
Value | Notes
---|---
`AUTOFILL`|
`BOOKMARKS`|
`EXTENSIONS`|
`NOTES`|
`PASSWORDS`|
`PREFERENCES`|
`TYPED_URLS`|


### [Enum] vivaldi.sync.DisableReason
Value | Notes
---|---
`ENTERPRISE_POLICY`|
`FLAG`|
`NOT_SIGNED_IN`|
`PLATFORM_OVERRIDE`|
`UNRECOVERABLE_ERROR`|
`USER_CHOICE`|


### [Enum] vivaldi.sync.EngineState
Value | Notes
---|---
`CLEARING_DATA`|
`CONFIGURATION_PENDING`|
`FAILED`|
`STARTED`|
`STARTING`|
`STARTING_SERVER_ERROR`|
`STOPPED`|


### [Enum] vivaldi.sync.ProtocolErrorType
Value | Notes
---|---
`CLEAR_PENDING`|
`CLIENT_DATA_OBSOLETE`|
`DISABLED_BY_ADMIN`|
`MIGRATION_DONE`|
`NOT_MY_BIRTHDAY`|
`PARTIAL_FAILURE`|
`SUCCESS`|
`THROTTLED`|
`TRANSIENT_ERROR`|
`UNKNOWN`|


### [Enum] vivaldi.sync.SyncNotificationClientStatus
Value | Notes
---|---
`CONNECTED`|
`DISCONNECTED`|


### [Enum] vivaldi.sync.SyncerError
Value | Notes
---|---
`CANNOT_DO_WORK`|
`DATATYPE_TRIGGERED_RETRY`|
`NETWORK_CONNECTION_UNAVAILABLE`|
`NETWORK_IO_ERROR`|
`SERVER_MORE_TO_DOWNLOAD`|
`SERVER_RESPONSE_VALIDATION_FAILED`|
`SERVER_RETURN_CLEAR_PENDING`|
`SERVER_RETURN_CLIENT_DATA_OBSOLETE`|
`SERVER_RETURN_CONFLICT`|
`SERVER_RETURN_DISABLED_BY_ADMIN`|
`SERVER_RETURN_INVALID_CREDENTIAL`|
`SERVER_RETURN_MIGRATION_DONE`|
`SERVER_RETURN_NOT_MY_BIRTHDAY`|
`SERVER_RETURN_PARTIAL_FAILURE`|
`SERVER_RETURN_THROTTLED`|
`SERVER_RETURN_TRANSIENT_ERROR`|
`SERVER_RETURN_UNKNOWN_ERROR`|
`SERVER_RETURN_USER_ROLLBACK`|
`SYNC_AUTH_ERROR`|
`SYNC_SERVER_ERROR`|
`SYNCER_OK`|
`UNSET`|
