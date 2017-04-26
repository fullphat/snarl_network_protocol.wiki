1. [Introduction](#introduction)
1. [Requests](#requests)  
   i. [`FORWARD`](#forward)  
   ii. [`NOTIFY`](#notify)  
   iii. [`REGISTER`](#register)  
   iv. [`SUBSCRIBE`](#subscribe)  
   v. [`UNSUBSCRIBE`](#unsubscribe)
1. [Responses](#responses)  
   i. [`FAILED`](#failed)  
   ii. [`SUCCESS`](#success)
1. [Out-of-Cycle](#out-of-cycle)  
   i. [`CALLBACK`](#callback)  
   ii. [`GOODBYE`](#goodbye)  


# Introduction
Re-cap...

# Requests

## `FORWARD`

### Required Entries

|Name|Description|
|----|-----------|
|`source`|The name of the application sending the forwarded notification|

### Optional Entries


### Notes

* Must not include `app-id:` or `event-id` parameters;
* The server will use the client's IP address to help identify the source of the forwarded message.

### Example

    SNP/3.1 FORWARD
    source: My App
    title: Daily Notice
    text: The fire alarm will be tested at 11am today
    icon: stock:system-info
    END


## `SUBSCRIBE`

### Required Entries

|Name|Description|
|----|-----------|
|`forward-to`|The URL to send subsequent forwarded notifications to.|
|`reply-port`|The port to send subsequent forwarded notifications to.|
|`uid`|A unique identifier for the subscription.|

### Optional Entries

|Name|Description|
|----|-----------|
|`filter`|One or more application identifiers separated by semicolons.|
|`filter-type`|Either `inclusive` or `exclusive`.|

### Notes

* The client can request all notifications, or only certain notifications, however the server ultimately decides which notifications it will forward;
* The server may require authentication - if so, the authentication details must be included in the request header in the normal way.  See the [Security](security) section for further information;
* Subscription servers _should_ handle both types of forwarding, however they are not obligated to do so.  When sending a `SUBSCRIBE` request, the client _must_ check the returned status to ensure the server accepted the request;
* The uid should be a string of alphanumeric characters (a [GUID](https://msdn.microsoft.com/en-us/library/system.guid(v=vs.110).aspx) is a good example);
* Supplying both `reply-port` and `forward-to` is invalid and will return an error;
* See [this guide](Subscribing-to-notifications) for more detail - and a worked example - on subscriptions.


A subscription is a request from a client to a server where the client asks to receive notifications from the server.  The notifications will be sent as forwarded messages, rather than traditional notifications.  

Subscriptions can take two forms: notifications can be forwarded to a URL as an HTTP `POST` request, or they can be sent as an SNP 3.1 `FORWARD` message to a port on the same computer as the client.

Subscriptions must include a unique identifier (uid) which is used when unsubscribing and should also be sent by the server when it needs to issue a `GOODBYE` response.  


### Examples

Straightforward request which asks for notifications to be sent to port 5000:

    SNP/3.1 SUBSCRIBE
    uid: my_lame_uid
    reply-port: 5000
    END

Same, but using authentication:

    SNP/3.1 SUBSCRIBE MD5:ABCDEF1234.9876543210
    uid: my_lame_uid
    reply-port: 5000
    END

Request which asks for notifications to be sent to `http://mysever:4444/bucket/`:

    SNP/3.1 SUBSCRIBE
    uid: my_lame_uid
    forward-to: http://mysever:4444/bucket/
    END

## `UNSUBSCRIBE`

### Required Entries

|Name|Description|
|----|-----------|
|uid|The unique identifier used in the initial subscription.|

### Optional Entries
None.

### Notes

* The request must be issued from the same IP address that was used for the initial subscription.  
* Once a client is unsubscribed, it may resubscribe using either the same or a different password.

### Example

    SNP/3.1 UNSUBSCRIBE
    uid: my_lame_uid
    END



# Responses

## `CALLBACK`
### Standard Content
If a `reply-port` or `forward-to` URL is specified in a `NOTIFY` request, resulting callbacks will be sent to the port or URL provided as a `callback` response.  The following will be included in the response:

### Optional Content
### Notes

* If a `uid` was supplied when the notification was created, the same `uid` will be returned in the callback
* Any `data-*` parameters supplied when the notification was created will also be returned in the callback
* The server may also include additional information in terms of `x-` headers

### Example
The following callback message indicates that a notification was closed by the end user.  The notification was created with a `uid` of `my_lame_uid` and included some additional `data-` parameters:

    SNP/3.1 CALLBACK
    uid: my_lame_uid
    data-guardian: Len
    data-wossname: cheese
    data-place: On The Bus
    END

## `FAILED`
A `FAILED` response indicates the request could not be processed by the server for some reason.

### Standard Content

|Name|Requirement|Description|
|----|-----------|-----------|
|`error-number`|Mandatory|The Snarl status code of the error as a positive integer|
|`error-name`|Mandatory|The Snarl status code as a string|
|`reason`|Mandatory|Further context or supporting information explaining the error.  Must be included, but may be blank|

### Optional Content
Servers may include additional information in the form of `x-` header entries.  Servers _must not_ return `data-` entries however. 

### Notes
None.

### Example

    SNP/3.1 FAILED
    error-number: 202
    error-name: NotRegistered
    reason:
    END



## `GOODBYE`

Sent by a subscription server when it is closing.  This can be used to notify subscribers that they should no longer expect to received forwarded notifications.  The subscriber is free to attempt to reconnect (as the server may be restarting), but should wait a short period of time (at least 30 seconds) before doing so.

### Standard Content


### Optional Content

### Notes

> TBC: Response should include the `UID` of the subscription.

### Example

    SNP/3.1 GOODBYE
    uid: some_uid
    END


## `SUCCESS`

### Standard Content
None.

### Optional Content
A success response may contain additional information, however this will be relevant to the request the response pertains to.

Servers may include additional information in the form of `x-` header entries.  Servers should not return `data-` entries however.

### Notes

### Examples

Example returning some data:

    SNP/3.1 SUCCESS
    data-example: some data here
    data-value: 23
    END

Example returning no extra data:

    SNP/3.1 SUCCESS
    END


