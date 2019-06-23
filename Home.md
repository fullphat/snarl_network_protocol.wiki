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
1. [Advanced Topics](#advanced)  
   i. [Handling Client Errors](#handling-client-side-errors)  


# Introduction
SNP is a platform-agnostic network protocol used to transmit notifications between computers on the same network, or even across the Internet.  It's highly extensible and is both easy to read and [easy to implement](SNP-Libraries).

This is an example SNP 3.1 request and response:

```HTTP
SNP/3.1 NOTIFY
title: Hello, world!
text: Notifications are easy...
icon: !system-info
END
```

```HTTP
SNP/3.1 SUCCESS
END
```

There's also a version which works over HTTP, called SNP/HTTP:

```HTTP
GET /v1/notify?title=Hello, World! HTTP/1.1
Host: 192.168.1.16:8888
User-Agent: curl/7.54.0
Accept: */*
  
```

```HTTP
{
  "Meta": {
    "Success": true,
    "Code": 252,
    "Text": "Created",
    "Message": "",
    "Host": "GANYMEDE",
    "Server": "Snarl 5.1.0"
  },
  "Content": {
    "Value": 452
  }
```

## Communication Overview

Communication takes place between a client and a server, with the client initiating the request and the server responding to the request appropriately.  The client and server may be on the same host, on different hosts on the same network, or on different hosts on different networks.  In all cases, the process is the same:

1. The client opens a connection to the server
1. The client issues a request
1. The server takes action and issues an appropriate response
1. The client then closes the connection

A client should always receive its response from the server and act accordingly based on the response received to each request, as they may differ even if the request remains the same.  For example: a client may generate a series of notifications, which the end user eventually mutes.  Once the client detects subsequent notifications have been muted, it should cease to send further notifications, or at least respond accordingly.

A client may decide to give up after a period of time should no response be received, in which case it should end its wait cycle and return a `TimedOut` response code itself.

### Signals

In addition to the above request-response cycle, Snarl provides the ability for applications to receive messages sent asynchronously.  These messages are known as _signals_ and can be received by the client separately, and at any time.  The most common signal is when Snarl notifies that a user has interacted with a notification in some way.  Other signals include the notification disappearing without user interaction, or a subscribed-to server notifying that it is no longer offering subscriptions.

> ![info](http://fullphat.net/docs/icons/info.png)See the individual protocol documentation for further details as implementation of signals typically differs between protocols.


## Variants

The table below lists the different SNP variants.  In general, previous versions of SNP remain supported, however all but SNP 3.1 and SNP/HTTP v1 are considered deprecated:

|Version|Details|Status
|:------:|-------|:--:|
|[SNP/HTTP](SNP-HTTP-v1)|SNP/HTTP is considered the platform of choice for applications which work better using HTTP rather than raw TCP/IP sockets, or for applications intended to work over the Internet, such as our [SnarlStorm](snarlstorm) iOS app.|Current|
|[SNP 3.1](SNP-3.1-Developer-Guide)|Introduced in Snarl 5.0 and features a much more structured request/response cycle, along with wider access to the Snarl API.|Current|
|SNP 3.0|This variant is considered deprecated (see here for commentary on why we've made this decision).  Applications should target SNP 3.1.|Withdrawn|
|[SNP 2](SNP-2)|This replaced SNP 1 when the Snarl API was revised to use a URL `path?query` format.  SNP 2 simply wraps the raw API with a network protocol.  This has advantages - it allows for full access to the raw Snarl API, making it largely future-proof - but also some challenges such as that it does not support authorisation or encryption.|Deprecated|
|[SNP 1](SNP-1)|The original version of the protocol.  Any applications still using SNP 1.x should be migrated to SNP 3.1.|Deprecated|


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







# Security

Security covers two parts: authorisation and _encryption_.  Authorisation ensures the receiving server trusts incoming messages from a particular client by validating that they both share a common secret (typically a password); encryption protects the contents of the message from inspection during its journey from the client to the server.

> ![info](http://fullphat.net/docs/icons/info.png)Messages can include authorisation without including encryption, however the reverse is not true, as encrypted messages rely on the key created during the authorisation process.

## Authorisation

To authorise a message, the password must be translated into a key hash using a supported hash algorithm and salt value.  See the [Developer Guide](Snarl-Developer-Guide#authorisation) for details on how to generate these values.  This information is then included with the request when it is sent to the server.

> ![note](http://fullphat.net/docs/icons/warning.png)Note that authorisation is not the same as authentication.  Authentication applies to individual application registrations and ensures that one application cannot spoof notifications from another application.

## Encryption

Encrypting a message requires both authorisation and a valid encryption algorithm and initialisation value.  These are then used to encrypt the request content itself.  Typically the content is encrypted into a byte array which is then hex-encoded as a single line, however the actual implementation is protocol-specific.

# Advanced

## Handling Client-Side Errors

Some error conditions occur at the client end rather than at the server.  Some examples include:

* Server host can't be found
* Server host rejected the connection
* Timed out sending the request or receiving the response

It is the client's responsibility to handle these error conditions accordingly.  The SNP specification defines standard error codes for these conditions, and client libraries should use these error codes when handling client-side errors.


