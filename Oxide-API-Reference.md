> ![Warning](http://fullphat.net/docs/icons/warning.png) _**This is provisional documentation.**_
> _Applications should not attempt to implement any features listed in this document, other than for development or testing purposes.  The documentation is provided for open access to encourage interest in forthcoming features and to solicit feedback and suggestions. It is therefore provided "as is" and is subject to ongoing change and revision._

## Registering and Unregistering

### Registering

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

### Unregistering

Applications unregister by calling the `DELETE /v2/apps/` endpoint, passing both the private identifier and the password used when it was first registered.  Usually, an application would only unregister as part of its uninstallation process.

> ![Warning](http://fullphat.net/docs/icons/warning.png) _Typically, applications should not need to unregister themselves with Snarl.  Unregistering with Snarl causes any customisation the user has created to be lost, and will require your application to re-register with Snarl._

## Events

### Creating an Event


### Deleting an Event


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




> ![Warning](http://fullphat.net/docs/icons/warning.png) _This is provisional documentation.  Applications should not attempt to implement any features listed in this document, other than for development or testing purposes.  The documentation is provided for open access to encourage interest in forthcoming features and to solicit feedback and suggestions. It is therefore provided "as is" and is subject to ongoing change and revision._

1. [Overview](#overview)
1. [Objects](#objects)
1. [Endpoints](#endpoints)

# Overview


# Objects

|Object|Description|
|------|-----------|
|[`application`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#application)|Describes a particular application registration|
|[`applications`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#applications)|Contains an array of [`application`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#application) objects
|[`data`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#data)|Response data object|
|[`event`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#event)|Describes a single event class|
|[`events`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#events)|Contains an array of [`event`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#event) objects
|[`meta`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#meta)|Response metadata|
|[`notification`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#notification)|Describes a particular notification|
|[`notifications`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#notifications)|Contains a list of [`notification`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#notification) objects


# Endpoints
The following endpoints are currently defined:

| Endpoint|Description|
| ------------- |-------------|
| [`/apps`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Endpoints#apps)|Manages application registrations|
| [`/events`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Endpoints#events)| Manages application event creations and deletions|
| [`/notifications`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Endpoints#notifications)|Manages notifications|
| [`/info`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Endpoints#info)|Returns information about the running instance of Snarl|