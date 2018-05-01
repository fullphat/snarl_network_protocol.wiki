> ![Warning](http://fullphat.net/docs/icons/warning.png) _**This is provisional documentation.**_
> _Applications should not attempt to implement any features listed in this document, other than for development or testing purposes.  The documentation is provided for open access to encourage interest in forthcoming features and to solicit feedback and suggestions. It is therefore provided "as is" and is subject to ongoing change and revision._

# Introduction

Oxide is the new name for the SNP/HTTP Snarl network protocol.  SNP/HTTP stands for "Snarl Network Protocol over HTTP", which - apart from being a bit of a mouthful - is also starting to become slightly inaccurate, especially with the latest iteration of this API - v2 - and this is largely why the name of the protocol has changed.  Note that this guide only covers Oxide v2; for earlier versions of SNP/HTTP see [here](x).

## Benefits

Compared to previous versions of SNP/HTTP, Oxide v2:

* Adopts a RESTful approach
* Will support authorisation
* Will support secure transmission (via HTTPS)
* Defines a small number of endpoints
* Uses JSON as the mechanism of choice for passing data back and forth
* Provides a greater level of access to Snarl metadata than other transports (including Win32)

## Standards

Oxide enforces a number of standards in order to ensure a consistent approach.  If you've worked with other RESTful APIs, these should be very familiar:

* `POST` methods create or add artefacts
* `GET` methods retrieve information
* `DELETE` methods delete or remove artefacts
* All `POST` methods must use `application/json` as the content type
* The custom headers `oxide-auth-type`, `oxide-auth-keyhash` and `oxide-auth-salt` will be used to authorise communication with Snarl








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