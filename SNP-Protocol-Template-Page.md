1. [Introduction](#introduction)
1. [Overview](#overview)  
   i. [Metrics](#metrics)  
1. [Message Structure](#messages)  
   i. [Request](#request)  
   ii. [Response](#response)  
   iii. [Signal](#signal)
1. [Forwarding](#forwarding)
1. [Subscriptions](#subscriptions)
1. [Security](#security)  
   i. [Authorisation](#authorisation)  
   ii. [Encryption](#encryption)

# Introduction

>![note](http://fullphat.net/docs/icons/warning.png)Important.

>![info](http://fullphat.net/docs/icons/info.png)Useful.

# Overview

## Communication Cycle


## Metrics

### Default Port

### Text Encoding
_Content values should be encoded as UTF-8._


# Messages

## Format



## Request

### Header

**`syntax`**

|Item|Description|
|:----:|-----------|
|`name`|Text.|

### Content



### Example Request

```HTTP
...
```

## Response

### Header

**`syntax`**

|Item|Description|
|:----:|-----------|
|`name`|Text.|

### Content

### Example Response

```HTTP
...
```

## Signal

### Header

**`syntax`**

### Content



### Example Signal

```HTTP
...
```


# Forwarding

Forwarding acts as a compromise between applications not having to register themselves with Snarl and the end user still being protected from unsolicited notifications.  A forwarded notification follows a very similar structure to a standard `NOTIFY` request; with the following exceptions:

* The request type is set as `FORWARD`
* The `source:` field must be populated
* The `app-id:` and `event-id:` fields must not be populated

### Example

```HTTP
SNP/3.1 FORWARD
source: Weather Alerts
title: Weather Warning
text: Strong winds are forecast for the next 48 hours
icon: !weather-warning
END
```

>![note](http://fullphat.net/docs/icons/warning.png)Forwarded notifications may be blocked by the end user at a global level, or at a receiver level.  The source provided may also be blocked.  Consequently, sending applications must check the response received and cease sending further notifications if required.

# Subscriptions

A subscription is a request from a client to a server where the client asks to receive notifications from the server.  The notifications will be sent as forwarded messages, rather than traditional notifications.  

Subscriptions can take two forms: notifications can be forwarded to a URL as an HTTP `POST` request, or they can be sent as an SNP 3.1 `FORWARD` message to a port on the same computer as the client.

Subscriptions must include a unique identifier (uid) which is used when unsubscribing and should also be sent by the server when it needs to issue a `GOODBYE` response.  

### Examples

Straightforward request which asks for notifications to be sent to port 5000:

```HTTP
SNP/3.1 SUBSCRIBE
uid: my_lame_uid
reply-port: 5000
END
```

Same, but using authorisation:

```HTTP
SNP/3.1 SUBSCRIBE MD5:ABCDEF1234.9876543210
uid: my_lame_uid
reply-port: 5000
END
```

Asks for notifications to be sent to `http://mysever:4444/bucket/`:

```HTTP
SNP/3.1 SUBSCRIBE
uid: my_lame_uid
forward-to: http://mysever:4444/bucket/
END
```

# Security

## Authorisation

**`syntax`**

|Item|Description|
|:----:|-----------|
|`name`|Text.|

### Example

```HTTP
...
```

## Encryption

**`syntax`**

|Item|Description|
|:----:|-----------|
|`name`|Text.|


### Example

```
...
```

