> ![Warning](http://fullphat.net/docs/icons/warning.png) _This is provisional documentation.  Applications should not attempt to implement any features listed in this document, other than for development or testing purposes.  The documentation is provided for open access to encourage interest in forthcoming features and to solicit feedback and suggestions. It is therefore provided "as is" and is subject to ongoing change and revision._

1. [Overview](#overview)
1. [Objects](#objects)
1. [Endpoints](#endpoints)

# Overview

### Base URI
The base URI for SNP/HTTP V2 is `/v2`.  So, if Snarl is running on host `ninja`, and it's listening for SNP/HTTP on port 4444, an example call would be:

`http://ninja:4444/v2/authorise`

### Content
`POST` requests require a request body that is formatted as JSON.  All responses (except when calling the root endpoint) are formatted as JSON.

### Arguments
With the exception of `/authorise`, every request must include an `access_token` as an argument within the URL query.  For example:

`GET` `http://ninja:4444/v2/notifications?access_token=00000001`

### Headers
All `POST` requests must set `Content-Type` to `application/json`.  Other than that, no specific headers are required.

### Methods

* `GET` requests are used to return information

* `POST` requests create new things like application registrations, events and notifications

* `DELETE` requests unregister applications, remove events and hide notifications

### Responses
All responses follow a similar pattern to that of (SNP/HTTP v1) responses.  Two objects can be returned: either `success` or `failed`.

# Objects
Typically all responses will either contain a `success` object or a `failed` object. In the case of a `success` object being returned, this may contain other standard objects; in the case of a `failed` object being returned, this will contain details of exactly what went wrong.

|Object|Description|
|------|-----------|
|[`application`](#https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#application)|Describes a particular application registration|
|[`applications`](#https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#applications)|Contains an array of [`application`](#https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#application) objects
|[`event`](#https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#event)|Describes a single event class|
|[`events`](#https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#events)|Contains an array of [`event`](#https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#event) objects
|[`failed`](#https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#failed)|General failure response|
|[`notification`](#https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#notification)|Describes a particular notification|
|[`notifications`](#https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#notifications)|Contains a list of [`notification`](#https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#notification) objects
|[`success`](#https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#success)|General success response|





# Endpoints
The following endpoints are currently defined:

| Endpoint|Description|
| ------------- |-------------|
| [`/apps`](#apps)|Manages application registrations|
| [`/authorise`](#authorise)|Generates an `access_token` that allows access to the rest of the API|
| [`/events`](#events-1)| Manages application event creations and deletions|
| [`/notifications`](#notifications)|Manages notifications|
| [`/info`](#info)|Returns information about the running instance of Snarl|

## `/apps`
This endpoint manages application registrations.  Your application can register multiple applications with Snarl, however typically it would only ever register one.

|Method|Function|Description|
|------|--------|-----------|
|`POST`|[`/apps`](#post-apps)|Registers an application|
|`DELETE`|[`/apps/{app-id}`](#delete-apps)|Unregisters an application|
|`GET`|[`/apps`](#get-apps)|Returns an [`applications`](#applications) object that lists all apps registered with the supplied `access_token`|
|`GET`|[`/apps/{app-id}`](#notifications)|Returns an [`application`](#application) which contains information about the specified application|


### `POST` `/apps`
Registers an application with Snarl.

#### Required Arguments

|Name|Description|
|----|-----------|
|`app-id`|The (application identifier) to use.|
|`title`|The application’s name as displayed to the end user.|

#### Optional Arguments

|Name|Description|
|----|-----------|
|`hint`|Free-form hint text that describes the application to the end user.|
|`icon`|The icon to use, this can be any of the standard (Snarl API icon types).|

#### Response
If the application was registered successfully, you’ll get a [`success`](#success) response with the application’s identifier included.  If the application wasn’t registered successfully, you’ll get a [`failed`](#failed) response with suitable error information.

Possible reasons for failure include:
* An application with the same identifier is already registered with a different `access_token`
* Either of the `title` or `app-id` parameters were missing or invalid
* No access token was provided

#### Example

`curl http://ninja:4444/v2/apps?access_token=00000001 -d "{ 'app-id': 'myapp',  'title': 'My App' }"`

    {
      "success": {
        "app-id": "myapp"
      }
    }


### `DELETE` `/apps/{app-id}`
Unregisters an application.

#### Required Arguments

|Name|Description|
|----|-----------|
|`app-id`|The application identifier for the registration to delete.|

#### Optional Arguments
None.

#### Response
If the application was unregistered successfully, you’ll get a [`success`](#success) response with the application’s identifier included.  If the application wasn’t unregistered successfully, you’ll get a [`failed`](#failed) response with suitable error information.

Possible reasons for failure include:
* The application isn't registered
* The application was registered with a different `access_token`
* The `app-id` parameter was missing or invalid
* No access token was provided

#### Example

`curl -X DELETE http://ninja:4444/v2/apps/myapp?access_token=00000001`

    {
      "success": {
        "app-id": "my app"
      }
    }


### `GET` `/apps`
Retrieves a list of all applications registered using the provided `access_token`.

#### Arguments
None.

#### Response
If successful, you'll get a `Success` object that contains an `Applications` object which lists all the registrations you've made.  If you've not made any registrations, you'll still get the `Applications` object, only it will be empty.

If the request fails, you’ll get a (`failed`) response with suitable error information.  Possible reasons for failure include:

* No access token was provided
* An invalid access token was provided





### `GET` `/apps/{app-id}`
Returns information about a previously registered application

#### Example
`curl http://ninja:4444/v2/apps/myapp?access_token=00000001`

#### Response
If the application is registered, you’ll get a [`success`](#success) response that contains an [`application`](#application) object which describes the application.  If the application wasn’t registered successfully, you’ll get a (`failed`) response with suitable error information.  Possible reasons for failure include:
* The application isn't registered
* No access token was provided
* The application was registered using a different access token, or a different transport



## `/authorise`
This endpoint manages authenticating clients.  At this time it only exposes a single function, the endpoint itself.

### `GET` `/authorise`
Generates an `access_token` so the calling application can access the rest of the API.

#### Response
If authentication was successful, you’ll get a [`success` object](#success) returned with the `access_token` included.

#### Example

    {
      "success": {
        "access_token": "3fd94a8e-3add-48ec-ac29-649c9a2576a4"
      }
    }



## `/events`
Manages notification event classes.  The following functions are defined:

|Method|Function|Description|
|------|--------|-----------|
|`POST`|[`/events`](#post-events)|Adds one or more events to an application|
|`DELETE`|[`/events/{app-id}/{event-id}`](#delete-events)|Removes a specific event class from an application|
|`DELETE`|[`/events/{app-id}`](#delete-events)|Removes all events from the specified application|
|`GET`|[`/events/{app-id}`](#get-events)|Returns an [`events`](#events) object which contains details of the event classes assigned to the specified application|


### `POST` `/events`
Adds one or more events.  If a particular event exists, it will be updated with any new information provided.

#### Required Arguments

|Name|Description|
|----|-----------|
|`events`|A completed [`events`](#events) object containing the event classes to add or update.|

#### Optional Arguments
None.

#### Response
An empty [`success`](#success) object if all the event classes were added successfully.  If an error occurs, a [`failed`](#failed) object will be returned.  Note that any classes that were added will remain, but processing of further events will stop.

Possible reasons for failure include:
* The application isn't registered
* The `access_token` provided isn't valid
* An `event` object is invalid

#### Example

`x`

    {
      "success": {}
    }


### `GET` `/events/{app-id}`
Returns the events associated with registration `{app-id}`.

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



## `/notifications`
Manages notifications.

### `POST` `/notifications`
Creates a new notification.

#### Arguments

|Name|Required|Description|
|--------------|--------|-----------|
|`app-id`|Required|The application id of a previously registered application|
|`callback-dismissed`|Optional|A (managed callback) to process if the user dismisses the notification|
|`callback-expired`|Optional|A (managed callback) to process if the notification expires without any user interaction|
|`callback-invoked`|Optional|A (managed callback) to process if the user invokes the notification|
|`duration`|Optional|The number of seconds the notification should be displayed on-screen for|
|`event`|Optional|The event identifier to use or "" to use the default event.  Using the default event is not recommended - see the (developer guidelines) for more details|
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