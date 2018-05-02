## Overview
These endpoints allow applications to create and delete event classes within a particular application.

### Contents

* [`GET` /apps/{Guid}](#get-eventsguid): Returns the events for a particular application
* [`POST` /apps](#post-eventsappid): Adds one or more events to an application
* [`DELETE` /apps/{AppId}](#delete-events): Removes all events from an application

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


