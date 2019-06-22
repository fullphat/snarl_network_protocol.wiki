1. [Introduction](#introduction)
1. [Overview](#overview)
1. [Message Structure](#message-structure)  
   i. [Requests](#request-structure)  
   ii. [Responses](#response-structure)  
   iii. [Signals](#signal-structure)
1. [Forwarding](#forwarding)
1. [Subscriptions](#subscriptions)
1. [Security](#security)  
   i. [Authorisation](#authorisation)  
   ii. [Encryption](#encryption)

# Introduction

SNP/HTTP v1 is a revised implementation of [v0](SNP-HTTP-V0) which returns a JSON-formatted response, but uses the same request format as v0.  This should make migration from v0 to v1 very straightforward for most applications: only those applications which process the response will need some modification.

# Overview

## Communication Cycle

A SNP/HTTP conversation is held between a _client_ and a _server_ with the client initiating the request, and the server responding to the request appropriately.  The process is as follows:

1. Client opens a connection to the server
1. Client issues a request
1. Server takes action and issues an appropriate response
1. Client either closes the connection or repeats step 2

The client and server may be on the same physical machine, on different machines, or even split across the Internet.  If a client wishes to send a request and then close, it _must_ wait until it has received the response from the server, even if it does not plan to do anything with it.

## Other Metrics

### Default Port
SNP/HTTP is not tied to a specific port and there is no defined convention on default port.

### Text Encoding
Content values should be encoded as UTF-8.

# Messages
A SNP/HTTP v1 message is the same as a standard HTTP `GET` request.

Three message types are defined:

- **Request:** issued from a client to a server asking the server to do something;
- **Response:** issued from a server to a client in reply to a request.  The response will indicate whether the previous request succeeded or not;

## Request Format

The request format of SNP/HTTP v1 is identical to that of v0.  To modify your application to use SNP/HTTP V1, rather than using an endpoint of `/`, use the endpoint `/v1/`.  For example:

v0 request:

`/notify?title=Hello%20World%21&text=This%20is%20a%20test`

Equivalent V1 request:

`/v1/notify?title=Hello%20World%21&text=This%20is%20a%20test`

## Response Format

SNP/HTTP v1 returns a response formatted as JSON.  An example response looks like this:

```JSON
{
  "Meta": {
    "Success": false,
    "Code": 102,
    "Text": "UnknownCommand",
    "Message": "",
    "Host": "cs30",
    "Server": "Snarl 5.1.0"
  },
  "Content": null
}
```

Every response contains two objects: `Meta` and `Content`.  `Meta` will always be provided and indicates whether the request succeeded or not; `Content` will only be provided if the request succeeded, otherwise it will be `null`.

### Meta Object

The `Meta` object contains information about the response, specifically whether it was successful or not.

| Property| Type | Value  |
| ------------- |:-------------:| -----|
| `Success` | bool | `true` if the request was successful; `false` otherwise |
| `Code` | int | The status code in number form |
| `Text` | string | The status code in text form |
| `Message` | string | Further information relevant to the response |
| `Host` | string | The hostname the server is running on |
| `Server` | string | The name and version of the server |


### Content Object

if the request was successful, the `Content` object will contain a single `Value` integer field which will contain a value relevant to the request.  If the request was not successful, `Content` will be `null`:

```JSON
{
  "Meta": {
    "Success": true,
    "Code": 252,
    "Text": "Created",
    "Message": "Notification created",
    "Host": "cs30",
    "Server": "Snarl 5.1.0"
  },
  "Content": {
    "Value": 456
  }
}
```
