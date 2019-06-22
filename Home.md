# Introduction
The Snarl Network Protocol (abbreviated to "SNP", pronounced as _ess-en-pee_) is a platform-agnostic network protocol used to transmit notifications between computers on the same network, or even across the Internet.  It's highly extensible and is both easy to read and [easy to implement](SNP-Libraries).

This is an example SNP 3.1 request:

```HTTP
SNP/3.1 NOTIFY
title: Hello, world!
text: Notifications are easy...
icon: !system-info
END
```

And this is an example response:

```HTTP
SNP/3.1 SUCCESS
END
```

There's also a version which works over HTTP, called SNP/HTTP.  Here's an example SNP/HTTP request:

```HTTP
GET /notify?title=Hello,%20World!&text=This%20was%20encrypted&icon=!system-info HTTP/1.1
Host: 192.168.1.16:4444
Connection: Keep-Alive
```

And a corresponding response:

```HTTP
{
  "Meta": {
    "Success": true,
    "Code": 252,
    "Text": "NotificationCreated",
    "Message": "",
    "Host": "cs30",
    "Server": "Snarl 5.1.0"
  },
  "Content": null
}
```

## Communication Overview

Communication takes place between a _client_ and _server_ over TCP and follows the standard approach of a client initiating a connection to a server, sending a request, receiving a response and then closing the connection.

Unlike other client/server communications however, Snarl provides the ability for applications to receive messages sent asynchronously.  These out-of-cycle messages are known as _signals_ and can be received by the client separately, or can be sent to a web server in the form of a standard HTTP `GET` or `POST` request.

The most common signal is when Snarl notifies that a user has interacted with a notification in some way.  Other signals include the notification disappearing without user interaction, or a subscribed-to server notifying that it is no longer offering subscriptions.

## Protocol Versions

There are various versions of SNP available, however only SNP 3.1 and SNP/HTTP are in active development.  Both of these feature in Snarl R5.0.  New applications which target Snarl R5 are strongly encouraged to target [SNP 3.1](SNP-3.1-Developer-Guide) or [SNP/HTTP v1](SNP-HTTP-v1).

Previous versions of SNP will remain supported for now, however all but SNP 2.0 are deprecated:

|Version|Details|
|-------|-------|
|[SNP 1](SNP-1)|The original version of the protocol.  Any applications still using SNP 1.x should be migrated to SNP 3.1 if possible, with an alternative of SNP 2.|
|[SNP 2](SNP-2)|This replaced SNP 1 when the Snarl API was revised to use a URL `path?query` format.  SNP 2 simply wraps the raw API with a network protocol.  This has advantages - it allows for full access to the raw Snarl API, making it largely future-proof - but also some challenges - it does not support authorisation or encryption.|
|SNP 3.0|This variant is considered deprecated (see here for commentary on why we've made this decision).  Applications should target SNP 3.1 once it is released, and SNP 2.0 in the meantime.|
|[SNP 3.1](SNP-3.1-Developer-Guide)|Introduced in Snarl 5.0 and features a much more structured request/response cycle.  You are strongly advised to target this variant over 3.0.|
|[SNP/HTTP](Oxide-Developer-Guide)|There are three iterations of SNP/HTTP: v0, v1 and v2 with version 2 following a RESTful approach.  SNP/HTTP is considered the platform of choice for applications which work better using HTTP rather than raw TCP/IP sockets.|

# Message Structure

Each message contains:

* A header
* Some content (optional for some messages)
* A terminator

The header, content and terminator, as well as the layout of the message itself, vary depending on the version of the protocol used.

## Message Types

Three types of message are currently defined:

* Request
* Response
* Signal

### Request

A request is sent _from_ a client _to_ a server.  A request requires the server to take some of action, however the server may choose to accept or reject it.  Either way, the server sends a _response_ message indicating success or failure.

### Response

A response is received _by_ a client _from_ a server in response to a previous request.  The response will typically indicate the result (success or failure) of a previous request and may provide further information (for example, extended error information in the case of a failure) depending on the nature of the request.

### Signal

These messages can be received at any time due to the asynchronous nature of when a notification may expire, or when the user may react to a notification.  Out-of-cycle messages may be received on a listening TCP port or `POST`ed to a URL, either of which is specified by the client when the request that created the notification was sent.  Out of cycle messages do not need to be responded to.