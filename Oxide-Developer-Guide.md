> ![Warning](http://fullphat.net/docs/icons/warning.png) _**This is provisional documentation.**_
> _Applications should not attempt to implement any features listed in this document, other than for development or testing purposes.  The documentation is provided for open access to encourage interest in forthcoming features and to solicit feedback and suggestions. It is therefore provided "as is" and is subject to ongoing change and revision._

Oxide is the new name for the SNP/HTTP Snarl network protocol.  SNP/HTTP stands for "Snarl Network Protocol over HTTP", which - apart from being a bit of a mouthful - is also starting to become slightly inaccurate, especially with the latest iteration of this API - v2 - and this is largely why the name of the protocol has changed.  Note that this guide only covers Oxide v2; for earlier versions of SNP/HTTP see [here](http://snarl.fullphat.net/content/developers/snarl-network-protocol-snp/snphttp).

## Key Principles

Compared to previous versions of SNP/HTTP, Oxide v2:

* Adopts a RESTful approach (more on this below)
* Will support authorisation
* Will support secure transmission (via HTTPS)
* Defines a small number of structured endpoints
* Defines standard request and response objects
* Uses JSON as the mechanism of choice for passing data back and forth
* Provides a greater level of access to Snarl metadata than other transports (including Win32)

## Standards

Oxide enforces a number of standards in order to ensure a consistent approach.  If you've worked with other RESTful APIs, these should be very familiar.

### Methods

* `POST` methods create or update artefacts
* `GET` methods retrieve information
* `DELETE` methods delete or remove artefacts
* Other methods (e.g. `PUT`) are not currently used

### Content type

* All `POST` methods must use `application/json` as the content type

### Headers

* The custom header `oxide-password` is used to specify a password where one is required
* The custom headers `oxide-auth-type`, `oxide-auth-keyhash` and `oxide-auth-salt` will be used to authorise communication with Snarl

### Resource Identifiers

* When retrieving information, use the application or event Guid.  This is publicly available (e.g. by calling `GET /apps`).
* When creating, updating or deleting, you must use the application or event identifier.  This is not publicly available and is usually only known by the application itself.

### Authentication

* Retrieving information does not require authentication
* Modifying or deleting requires authentication

## Key Metrics

### Base URI
The base URI for SNP/HTTP V2 is `/v2`.  So, if Snarl is running on host `cs30`, and it's listening for Oxide requests on port 4444, a hypothetical URL would look like this:

```HTTP
http://cs30:4444/v2/notifications
```

### Content
`POST` requests require a request body that is formatted as JSON.  All responses (except when calling the root endpoint) are formatted as JSON.

### Responses
Every request generates the same response, which will contain two objects:

* [`meta`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#meta): indicates whether the request was successful or not, and may contain additional metadata such as the responding server name and response timestamp.  If the request was not successful, the meta object may also contain a human-readable explanation of why it failed;

* [`data`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#data): if the request was successful, information provided in response to the request will be in here.  If the request was not successful, an empty object will be returned.

#### Example Success Response

```JSON
{
  "meta": {
    "code": 201,
    "text": "Created"
  },
  "data": {
    "id": "a7fdb4de-e462-4866-89ce-7b4d28929255"
  }
}
```

#### Example Failure Response

```json
{
 "meta": {
   "code": 404,
   "text": "NotFound",
   "reason": "Application 'foo.bar' isn't registered."
  },
  "data": null
}
```






# Authorisation

> ![Warning](http://fullphat.net/docs/icons/warning.png) _**Not currently implemented:** However, the hash algorithm, key hash and salt would be passed in the `oxide-authorisation` header of each request if the transport is password-protected.  This would use the same format as SNP 3.1._

### Example

```HTTP
oxide-auth-type: SHA256
oxide-auth-keyhash: 0000000000000000
oxide-auth-salt: 123456
```

# Registering an application

Applications are registered by `POST`ing an Oxide [`registration`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#registration) object to Snarl.  Let's say we want to register application `foo.bar` with Snarl:

```
curl -H "Content-Type: application/json" "http://192.168.1.1:8080/v2/apps" -d "{ \"app-id\": \"foo.bar\", \"title\": \"Foo.Bar\" }"
```

Returns:

```json
{
   "meta": {
    "code": 201,
    "text": "Created"
  },
"data": {
    "app-id": "foo.bar",
    "title": "Foo.Bar",
    "type": "Application",
    "first_registered": "Sun, 11 Mar 2018 19:05:21 GMT",
    "last_registered": "Sun, 11 Mar 2018 19:05:21 GMT",
    "is_authorised": true,
    "is_secured": false,
    "icon": "C:\\Users\\foo\\AppData\\Local\\Temp\\b5753472-8fb7-42c4-949d-df80ef025bfd.png"
  }
}
```

Indicating that the application was successfully registered.  Note that the `data` object in the response contains the corresponding [`application`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#application) object for the registered application.

Snarl R5.0 only needs an application to be registered once rather than each time Snarl is launched.


# Creating an event


# Displaying a notification

We saw above how to create a simple notification using the built-in Grampf application to handle it.  Normally however, you'll register an application, create events, and then generate notifications against that application and one of the events you've added.

This is done by `POST`ing to the `/v2/notifications/` endpoint, passing the application identifier and event identifier to use in the URI, and details about the notification itself in the request body.

## Examples

Let's say we have an application registered as `app` with an event called `foo`.  We can create a simple notification as follows:

**`curl -H "Content-Type: application/json" "http://cs30:8080/v2/notifications/app/foo" -d '{ "title": "Hello, world!" }'`**

    {
      "success": {
        "id": "dc506c1b-bab8-4bdc-b8bb-ebf91a53366c"
      }

And the same notification, but using an icon that's stored on the machine displaying the notification:

**`curl -H "Content-Type: application/json" "http://server:8080/v2/notifications/app/foo" -d '{ "title": "Hello, world!", "icon": "c:/icons/home.png" }'`**


# Advanced Techniques

## Listening on more than just `localhost`

By default, Windows 7 and above limits the ability for web servers to only be able to listen for incoming connections on `localhost`.  To remove this restriction, do the following on the machine running Snarl:

* Launch an administrative Command Prompt
* Enter the following, replacing `8080` with the port number you've configured Snarl to listen for Oxide requests on:

`netsh http add urlacl url=http://+:8080/ user=Everyone listen=yes`

* Restart the listener by disabling it and then re-enabling it within Snarl.