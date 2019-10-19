
### [Listener] vivaldi.historyPrivate.onVisitModified



### vivaldi.historyPrivate.dbSearch()
Type | Argument | Notes
---|---|---
`object`|query|
`function`|callback|


### vivaldi.historyPrivate.deleteAllSearchTermsForKeyword()
Type | Argument | Notes
---|---|---
`integer`|keywordId|


### vivaldi.historyPrivate.deleteVisits()
Type | Argument | Notes
---|---|---
`object`|details|
`function`|callback|*(Optional)*


### vivaldi.historyPrivate.getTopUrlsPerDay()
Type | Argument | Notes
---|---|---
`number`|maxTopUrlResults|
`function`|callback|


### vivaldi.historyPrivate.getTypedHistory()
Type | Argument | Notes
---|---|---
`string`|query|
`integer`|prefixKeywordId|
`integer`|max_results|
`function`|callback|


### vivaldi.historyPrivate.migrateOldTypedUrl()
Type | Argument | Notes
---|---|---
`string`|url|
`number`|time|
`historyPrivate.TransitionType`|transitionType|


### vivaldi.historyPrivate.search()
Type | Argument | Notes
---|---|---
`object`|query|
`function`|callback|


### vivaldi.historyPrivate.setKeywordSearchTermsForURL()
Type | Argument | Notes
---|---|---
`string`|url|
`integer`|keywordId|
`string`|searchTerms|


### vivaldi.historyPrivate.visitSearch()
Type | Argument | Notes
---|---|---
`object`|query|
`function`|callback|


### [Enum] vivaldi.historyPrivate.HistoryResultSetGrouping
Value | Notes
---|---
`KEEP_ALL_DUPLICATES`|
`REMOVE_ALL_DUPLICATES`|
`REMOVE_DUPLICATES_PER_DAY`|


### [Enum] vivaldi.historyPrivate.TransitionType
Value | Notes
---|---
`AUTO_BOOKMARK`|
`AUTO_SUBFRAME`|
`AUTO_TOPLEVEL`|
`FORM_SUBMIT`|
`GENERATED`|
`KEYWORD`|
`KEYWORD_GENERATED`|
`LINK`|
`MANUAL_SUBFRAME`|
`RELOAD`|
`TYPED`|
