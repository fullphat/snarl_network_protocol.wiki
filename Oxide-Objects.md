## Contents

|Object|Description|
|------|-----------|
|[`application`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#application)|Describes a particular application registration|
|[`applications`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#applications)|Contains an array of [`application`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#application) objects
|[`event`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#event)|Describes a single event class|
|[`events`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#events)|Contains an array of [`event`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#event) objects
|[`failed`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#failed)|General failure response|
|[`notification`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#notification)|Describes a particular notification|
|[`notifications`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#notifications)|Contains a list of [`notification`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#notification) objects
|[`success`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#success)|General success response|

***


## `application`
Used when calling `POST` `/apps` to register an application.

|Parameter|Type|Description|
|---------|----|-----------|
|`app-id`|String|The application identifier|
|`title`|String|The name of the application as displayed to the end user|
|`icon`|String|The icon to use, which can be any (standard icon type)|

***

## `applications`
An array of [`application`](#application) objects.  This is returned by `GET` `/apps`.

|Parameter|Type|Description|
|---------|----|-----------|
|`applications`|Array|Array of [`application`](#application) objects|

***

## `event`
An `event` object describes a single event class.  These are typically used when calling `POST` `/events` to add one or more events to an application registration.

|Parameter|Type|Description|
|---------|----|-----------|
|`action`|String|The "When..." action description to display when this event class is used in a rule|
|`app-id`|String|The application identifier this event class relates to|
|`defaults`|Object|A `defaults` object containing notification defaults to use when applicable|
|`event-id`|String|The internal identifier of the event class|
|`name`|String|The name of the event class as presented to the end user|

***

## `events`
An `events` object describes one or more event classes.  This object is passed to `POST` `/events` when adding events to an application registration.

|Parameter|Type|Description|
|---------|----|-----------|
|`events`|Array|Array of [`event`](#event) Objects|

***

## `failed`
A failed request returns a single `failed` object containing the following parameters:

|Item|Type|Description|
|----|----|-----------|
|`error_number`|Int|the error code as an integer|
|`error_text`|String|the error as human-readable text|
|`hint`|String|further explanation of what went wrong|

### Example

    {
      "failed": {
        "error_number": 109,
        "error_text": "ArgMissing",
        "reason": "All calls to the v2 API (except /authorise) require an access token"
      }
    }

***

## `notification`
A `notification` object describes an individual notification.

### Parameters

|Name|Type|Description|
|----|----|-----------|
|`app_id`|String|The unique identifier of the application that generated the notification|
|`created`|String|Date and time when the notification was created in RFC1123 format|
|`data-*`|String|Any `data-` values that were supplied when the notification was created|
|`duration`|Integer|Number of seconds the notification was displayed for (or will be displayed for)|
|`event_id`|String|The event class used to display the notification, can be `""` if no event class was specified|
|`icon`|String|The path to the icon used, if one was specified|
|`id`|String|The notification's unique identifier|
|`is_visible`|Boolean|True if the notification is still visible on screen, False otherwise|
|`last_seen`|String|Date and time the notification was last displayed in RFC1123 format - this can be `""` if the notification hasn't been displayed yet|
|`priority`|Integer|A number between -63 and +63 where -63 is the lowest priority and 63 the highest - currently only priorities between -2 to +2 inclusive should be used, other values are reserved for future use|
|`scheduled`|String|Date and time the notification is/was scheduled for display in RFC1123 format|
|`text`|String|The notification text|
|`title`|String|The notification title|

### Example

    "notification": {
      "id": "b31a5434-1ee5-4864-9e0c-749781f5c435",
      "is_visible": false,
      "created": "Thu, 30 Mar 2017 19:40:58 GMT",
      "scheduled": "Thu, 30 Mar 2017 19:40:58 GMT",
      "last_seen": "Thu, 30 Mar 2017 19:40:58 GMT",
      "app_id": "c77cf0c7-3a18-4e11-81e7-969a957589d4",
      "event_id": "",
      "title": "Hello, world!",
      "text": "",
      "icon": "grampf.png",
      "duration": 10,
      "priority": 0
    }

***

## `notifications`
A `notifications` object contains an array of `notification` objects.

### Example

    "notifications": [
      {
        "id": "b31a5434-1ee5-4864-9e0c-749781f5c435",
        "is_visible": false,
        "created": "Thu, 30 Mar 2017 19:40:58 GMT",
        "scheduled": "Thu, 30 Mar 2017 19:40:58 GMT",
        "last_seen": "Thu, 30 Mar 2017 19:40:58 GMT",
        "app_id": "c77cf0c7-3a18-4e11-81e7-969a957589d4",
        "event_id": "",
        "title": "Hello, world!",
        "text": "",
        "icon": "grampf.png",
        "duration": 10,
        "priority": 0
      },
      {
        "id": "83f9d359-9f1a-4a78-b32d-73e3b0cf3e65",
        "is_visible": true,
        "created": "Thu, 30 Mar 2017 19:41:00 GMT",
        "scheduled": "Thu, 30 Mar 2017 19:41:00 GMT",
        "last_seen": "Thu, 30 Mar 2017 19:41:00 GMT",
        "app_id": "c77cf0c7-3a18-4e11-81e7-969a957589d4",
        "event_id": "",
        "title": "Hello, world!",
        "text": "",
        "icon": "rampf.png",
        "duration": 10,
        "priority": 0
      },
      {
        "id": "017412cd-989d-4540-ba4b-29f0108db54c",
        "is_visible": true,
        "created": "Thu, 30 Mar 2017 19:41:01 GMT",
        "scheduled": "Thu, 30 Mar 2017 19:41:01 GMT",
        "last_seen": "Thu, 30 Mar 2017 19:41:01 GMT",
        "app_id": "c77cf0c7-3a18-4e11-81e7-969a957589d4",
        "event_id": "",
        "title": "Hello, world!",
        "text": "",
        "icon": "grampf.png",
        "duration": 10,
        "priority": 0
      }
    ]

***

## `success`
A successful request returns a single `success` object.  This object will contain content relevant to the function that was called.  Note that the object will _always_ be present, but may be empty.

### Example

Success with `id` integer 528:

    {
      "success": {
        "id": 528
      }
    }

Success, but nothing to return:

    {
      "success": {}
    }

