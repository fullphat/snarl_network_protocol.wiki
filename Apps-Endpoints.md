## Overview
These endpoints allow applications register and unregister themselves.

### Contents

* [`GET` `/apps`](#get-apps): Returns all registered applications
* [`GET` `/apps/{Guid}`](#get-appsguid): Returns details for a particular application
* [`POST` `/apps](#post-apps`): Registers (or updates) an application
* [`DELETE` `/apps/{AppId}](#delete-appsappid`): Unregisters an application

### Usage

`GET` endpoints do not require authentication, and use the application's Guid as the resource identifier.  You can find the application's Guid by calling `GET /apps`.

`POST` and `DELETE` endpoints require the application's password (if one was specified during registration) to be included in the request `oxide-password` header.  These methods also require the application's identifier - as opposed to its Guid - to be used as the resource identifier.

## Endpoints

### `GET` `/apps`
### `GET` `/apps/{Guid}`

Returns details for all registered applications, or just for the application specified by `{Guid}`.  The root endpoint will return a list of [RegistrationInfo](x) objects; the resource-specific version will return a single [RegistrationInfo](x) object for the specified registration.

#### Authentication
Not required.

#### Request Body
Not required.

#### Response

UPDATE REQUIRED

|Code|Likely cause|
|-----------|-----------|
|`OK`|Specified events were added or updated successfully.|
|`400`|Incorrectly formatted data or at least one `event` object missing an `event-id` parameter|
|`401`|Transport authentication or application password protection mismatch|
|`NotFound`|The application specified in `AppId` isn't registered|

#### Notes

* Unlike other endpoints, this endpoint uses the application's Guid, not it's identifier.

---
### `POST` `/apps`
Registers an application.

#### Authentication
Recommended although not mandatory.  If the application has already been registered previously, and a password was supplied, the same password must be included.

#### Request Body

A [`Registration object`](x) with at least the `AppId` and `Title` fields completed.

```C#
public string AppId = "";
public string Title = "";
public string Icon = "";
public string Description = "";
public string Version = "";
public string ConfigurationUrl = "";
public List<EventContent> Events = null;
```

#### Response

UPDATE REQUIRED

|Code|Likely cause|
|-----------|-----------|
|`OK`|Specified events were added or updated successfully.|
|`400`|Incorrectly formatted data or at least one `event` object missing an `event-id` parameter|
|`401`|Transport authentication or application password protection mismatch|
|`NotFound`|The application specified in `AppId` isn't registered|

#### Notes

* Unlike other endpoints, this endpoint uses the application's Guid, not it's identifier.

#### Example

##### Request

`POST /apps`

##### Body

```json
{
  "AppId": "foo",
  "title": "App Foo",
  "icon": "!misc-chair",
  "description": "This is application Foo",
  "Version": "6.1.2.3.foo",
}
```

##### Response

```json
{
  "Meta": {
    "Code": 200,
    "Text": "OK",
    "Message": "",
    "Timestamp": "2018-05-02T11:56:23.9073312+01:00",
    "Host": "GANYMEDE",
    "Platform": "Win32NT",
    "PlatformVersion": "6.1.7601.65536"
  },
  "Data": {
    "Guid": "c6ce3fcd-043c-4e56-bebe-c407ae0b2bd1"
  }
}
```


---
### `DELETE` `/apps/{AppId}`

Unregisters the specified application.

#### Authentication
If a password was specified when the application was first registered, the same password must be included in the `oxide-password` header.

#### Request Body
Not required.

#### Response

UPDATE REQUIRED

|Code|Likely cause|
|-----------|-----------|
|`OK`|Specified events were added or updated successfully.|
|`400`|Incorrectly formatted data or at least one `event` object missing an `event-id` parameter|
|`401`|Transport authentication or application password protection mismatch|
|`NotFound`|The application specified in `AppId` isn't registered|

#### Notes

* 


