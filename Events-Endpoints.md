## Overview
These endpoints allow applications to create and delete event classes within a particular application.

### Contents

* [`GET` /events/{Guid}](#get-eventsguid): Returns the events for a particular application
* [`POST` /events/{AppId}](#post-eventsappid): Adds one or more events to an application
* [`DELETE` /events/{AppId}](#delete-events): Removes all events from an application
* [`DELETE` /events/{AppId}/{EventId}](#delete-events): Removes a specific event from an application

### Usage

`GET` endpoints do not require authentication, and use the application's Guid as the resource identifier.  You can find the application's Guid by calling `GET /apps`.

`POST` and `DELETE` endpoints require the application's password (if one was specified during registration) to be included in the request `oxide-password` header.  These methods also require the application's identifier - as opposed to its Guid - to be used as the resource identifier.

## Endpoints

### `GET` /events/{Guid}
Returns a list of [Event](x) objects associated with the application specified by `Guid`.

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
### `POST` /events/{AppId}
Adds or updates one or more events to the application specified by `AppId`.  If a particular event already exists, it will be updated with any new information provided.

#### Authentication

If a password was specified when the application was registered, the same password must be included in the `oxide-password` header of the request.

#### Request Body
Must be a list of one or more [Event](event) objects contains details of the events to create or update.

Example:

```json
[
  {
    "Id": "bar",
    "Name": "Bar",
    "Enabled": false,
  },
  {
    "Id": "bar2",
    "Name": "Bar2",
    "Enabled": true,
  },
  {
    "Id": "foo",
    "Name": "Foo",
  },
  {
    "Id": "foo2",
  },
]
```

#### Response

|Code|Likely cause|
|-----------|-----------|
|`OK`|Specified events were added or updated successfully.|
|`400`|Incorrectly formatted data or at least one `event` object missing an `event-id` parameter|
|`401`|Transport authentication or application password protection mismatch|
|`NotFound`|The application specified in `AppId` isn't registered|

#### Notes

* For requests containing multiple events, the response `Reason` will contain details of how many events were successfully updated or created.











---
### `GET` `/events/:appId`
Returns the events associated with the application specified by `:appId`.

#### Required Arguments

|Name|Description|
|----|-----------|
|`app-id`|The application identifier to retrieve information on.|

#### Optional Arguments
None.

#### Response
If the information was retrieved a [`success`](#success) object with an [`application`](#application) object included.  If an error occurs, a [`failed`](#failed) object will be returned.

Possible reasons for failure include:
* The specified application wasn't registered using the provided `access_token`.

#### Example

`x`

    {
      "success": {
        "app-id": "my app"
      }
    }


### `DELETE` `/events/{app-id}/{event-id}`
Removes the event with `{event-id}` from registration `{app-id}`.

#### Required Arguments

|Name|Description|
|----|-----------|
|`app-id`|The application identifier to retrieve information on.|
|`event-id`|The event identifier to retrieve information on.|

#### Optional Arguments
None.

#### Response
N.

Possible reasons for failure include:
* N

#### Example

`x`

    {
      "success": {
        "app-id": "my app"
      }
    }


***


## `/notifications`
This endpoint manages notifications.

            // POST    /v2/notifications/:appId[/:eventId]
            // GET     /v2/notifications/:appId[/:eventId]
            // GET     /v2/notifications/:guid
            // DELETE  /v2/notifications/:guid


|Method|Function|Description|
|------|--------|-----------|
|`POST`|[`/notifications/[:appId[/:eventId]]`](#x)|Displays a notification|

### `POST` `/notifications/[:appId[/:eventId]]`
Creates a new notification.

#### Path Arguments

|Name|Status|Description|
|----|------|-----------|
|`:appId`|Optional|Application identifier.|
|`:eventId`|Optional|Event identifier.|

#### Data Arguments

|Name|Status|Description|
|----|------|-----------|
|`callback-dismissed`|Optional|A (managed callback) to process if the user dismisses the notification|
|`callback-expired`|Optional|A (managed callback) to process if the notification expires without any user interaction|
|`callback-invoked`|Optional|A (managed callback) to process if the user invokes the notification|
|`duration`|Optional|The number of seconds the notification should be displayed on-screen for|
|`icon`|Optional*|The notification icon - this can be any (standard Snarl icon)|
|`password`|Optional|Password used during application registration, if one was provided|
|`priority`|Optional|The notification priority - can be one of `urgent`, `high`, `normal`, `low` or `ad hoc`|
|`scheduled`|Optional|The date and time when this notification should be displayed|
|`sound`|Optional|The sound to play|
|`text`|Optional*|The notification body text|
|`title`|Optional*|The notification title|

#### Notes
* One of `title`, `text` or `icon` must be provided.
* If the application was registered using a password, the same password must be included.  Use of passwords is highly recommended, see the (security) section for more information.
* Using the default event is not recommended - see the (developer guidelines) for more details|


#### Example
    {
        "title":"Hello, world!",
        "text":"Just a test...",
        "icon":"!misc-chair",
        "data-misc":"hello word",
        "data-number":"42",
        "callback-invoked":"http-post:http://localhost:8080/callback"
    }

### `GET` `/notifications/{guid}`
Returns information about a previously created notification

#### Required Arguments

|Name|Description|
|----|-----------|
|`a`|A.|

#### Optional Arguments
None.

#### Response
N.

Possible reasons for failure include:
* N

#### Example

`x`

    {
      "success": {
        "app-id": "my app"
      }
    }


### `DELETE` `/notifications/{guid}`
Removes a notification from the screen

#### Required Arguments

|Name|Description|
|----|-----------|
|`a`|A.|

#### Optional Arguments
None.

#### Response
N.

Possible reasons for failure include:
* N

#### Example

`x`

    {
      "success": {
        "app-id": "my app"
      }
    }

***

## `/info`
This endpoint provides information about Snarl itself.

### `GET` `/info/version`
Returns Snarl version information.

#### Required Arguments
None.

#### Optional Arguments
None.

#### Response
So long as Snarl is running, the following will be returned:

|Name|Type|Description|
|----|----|-----------|
|`api_version`|Integer|The (API version) of Snarl|
|`beta_release`|String|Details of the beta release of Snarl, or `""` if a general release version is running|
|`release_number`|String|The release of Snarl as a string|
|`snp_http_version`|String|The maximum version of SNP/HTTP supported by the running instance of Snarl|

#### Example
`curl http://host:4444/v2/info/version?access_token=00000001`

    {
      "success": {
        "release_number": "5.0",
        "beta_release": "Beta 2",
        "api_version": 47,
        "snp_http_version": "2.1"
      }
    }