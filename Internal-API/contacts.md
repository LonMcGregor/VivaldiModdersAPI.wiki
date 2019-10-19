

### [Listener] vivaldi.contacts.onContactChanged



### [Listener] vivaldi.contacts.onContactRemoved



### [Listener] vivaldi.contacts.onContactCreated



### vivaldi.contacts.addEmailAddress()
Type | Argument | Notes
---|---|---
`contacts.EmailAddressAddUpdate`|emailToAdd|
`function`|callback|*(Optional)*


### vivaldi.contacts.addPropertyItem()
Type | Argument | Notes
---|---|---
`contacts.AddPropertyDetails`|propertyToAdd|
`function`|callback|*(Optional)*


### vivaldi.contacts.create()
Type | Argument | Notes
---|---|---
`contacts.CreateUpdateDetails`|contact|
`function`|callback|*(Optional)*


### vivaldi.contacts.createMany()
Type | Argument | Notes
---|---|---
`array`|contactList|
`function`|callback|*(Optional)*


### vivaldi.contacts.delete()
Type | Argument | Notes
---|---|---
`string`|id|
`function`|callback|*(Optional)*


### vivaldi.contacts.getAll()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.contacts.getAllEmailAddresses()
Type | Argument | Notes
---|---|---
`function`|callback|


### vivaldi.contacts.removePropertyItem()
Type | Argument | Notes
---|---|---
`contacts.RemovePropertyDetails`|propertyToRemove|
`function`|callback|*(Optional)*


### vivaldi.contacts.update()
Type | Argument | Notes
---|---|---
`string`|id|
`contacts.CreateUpdateDetails`|changes|
`function`|callback|*(Optional)*


### vivaldi.contacts.updateEmailAddress()
Type | Argument | Notes
---|---|---
`string`|emailAddressId|
`contacts.EmailAddressAddUpdate`|emailToUpdate|
`function`|callback|*(Optional)*


### vivaldi.contacts.updatePropertyItem()
Type | Argument | Notes
---|---|---
`contacts.UpdatePropertyDetails`|propertyToUpdate|
`function`|callback|*(Optional)*


### [Enum] vivaldi.contacts.ContactPropertyName
Value | Notes
---|---
`PHONE_NUMBER`|
`POSTAL_ADDRESS`|
