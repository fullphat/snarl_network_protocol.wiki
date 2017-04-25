# Introduction
The Snarl Network Protocol (pronounced as "snap", abbreviated to "SNP") is a platform-agnostic network protocol used to transmit notifications between computers on the same network, or even across the Internet.  It's highly extensible and is both easy to read and easy to implement.  (There are libraries available for .net and Python.)

## Communication Overview
Communication takes place between a client and server over TCP.  Typically it is down to the client to manage the connection and terminate it when no further communication is required, however in some cases the server may terminate the connection.  The communication process is as follows:

1. Client creates a socket
1. Client connects to a server running on a remote computer
1. Client sends a request to the server
1. Client receives a reply from the server
1. Steps 3 and 4 repeat until either the client or server ends the connection
1. Out-of-cycle responses, such as callback events and notifications forwarded as the result of a subscription will be received by the client, but on a different port specified when the subscription was created, or the notification was sent.

## Protocol Versions

|Version|Details|
|-------|-------|
|[SNP 1](SNP-1)|The original version of the protocol. It is no longer in development and should be considered deprecated.  Any applications using SNP 1.x should be migrated to [SNP 2](SNP-2).|
|[SNP 2](SNP-2)|SNP 2 enhances SNP 1 by using a more traditional URL format for each request.  SNP 2 also allows for full access (with some limitations) to the raw Snarl API, making it largely future-proof.|
|SNP 3.0|This variant is considered deprecated (see here for commentary on why we've made this decision).  Applications should target SNP 3.1 once it is released, and SNP 2.0 in the meantime.|
|[SNP 3.1](SNP-3.1)|This will be introduced in Snarl 5.0 and features a much more structured request/response cycle.  You are strongly advised to target this variant over 3.0.|
|[SNP/HTTP](SNP-HTTP-Developer-Guide)|This is a spin-off protocol designed for use with web-based applications.  There are three iterations of SNP/HTTP: v0, v1 and v2.|

# Message Structure

A SNP message consists of:

* A header;
* Some content;
* A terminator.

The header, content and terminator vary depending on the version of the protocol used.

## Message Types

Four types of message are currently defined:

* Request
* Response
* Callback
* Forward

### Request Message

A SNP request is sent from a client (which may be Snarl, but will more likely be an application) to a server.  A request requires the server to take some of action, however the server may choose to accept or reject it.  Either way, the server sends a response message indicating success or failure.

### Response Message

A SNP response is received by a client from a server in response to a previous request.  The response will typically indicate the result (success or failure) of a previous request and may provide further information (for example, extended error information in the case of a failure) depending on the nature of the request.

### Callback

A callback is sent either when the user takes action on a notification, or when another event occurs, for example a notification expires without any user interaction.  Because notifications may be interacted with in any order, callbacks may arrive at the client in any order and at any time.  This requires special consideration in terms of the client behaviour and is usually handled by the transport and wrapper libraries.

### Forward

A forward message is sent once a client has successfully subscribed to notifications from a server.  The message will contain information about the notification, where it came from, and the notification's content.  Like callbacks, forwarded messages can arrive at any time and need special consideration.




