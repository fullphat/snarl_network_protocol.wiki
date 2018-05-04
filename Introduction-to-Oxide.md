> ![Warning](http://fullphat.net/docs/icons/warning.png) _**This is provisional documentation.**_
> _Applications should not attempt to implement any features listed in this document, other than for development or testing purposes.  The documentation is provided for open access to encourage interest in forthcoming features and to solicit feedback and suggestions. It is therefore provided "as is" and is subject to ongoing change and revision._

Oxide is the new name for the SNP/HTTP Snarl network protocol, which allows applications to create notifications using standard web requests.  Advantages of Oxide also include native encryption of requests by using HTTPS.

> ![Info](http://fullphat.net/docs/icons/info.png) _This guide covers Oxide v2; for earlier versions of SNP/HTTP see [here](http://snarl.fullphat.net/content/developers/snarl-network-protocol-snp/snphttp)._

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

### Base URI

The base URI for SNP/HTTP V2 is `/v2`.  So, if Snarl is running on host `cs30`, and it's listening for Oxide requests on port 4444, a hypothetical URL would look like this:

```HTTP
http://cs30:4444/v2/notifications
```

### Methods

* `POST` methods create or update artefacts
* `GET` methods retrieve information
* `DELETE` methods delete or remove artefacts
* Other methods (e.g. `PUT`) are not currently used

### Content type

* All `POST` methods must use `application/json` as the content type
* `POST` requests require a request body that is formatted as JSON
* All responses (except when calling the root endpoint) are formatted as JSON

### Headers

* If a password is required, it is passed in the `oxide-password` custom header
* The custom headers `oxide-auth-type`, `oxide-auth-keyhash` and `oxide-auth-salt` will be used to authorise communication with Snarl

### Resource Identifiers

* When retrieving information, use the application or event Guid.  This is publicly available (e.g. by calling `GET /apps`).
* When creating, updating or deleting, you must use the application or event identifier.  This is not publicly available and is usually only known by the application itself.

### Authentication

* Retrieving information does not require authentication
* Modifying or deleting requires authentication - this is achieved by including the password used when registering the application in the `oxide-password` header

### Responses
Every request generates the same response, which will contain two objects:

* [`meta`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#meta): indicates whether the request was successful or not, and may contain additional metadata such as the responding server name and response timestamp.  If the request was not successful, the meta object may also contain a human-readable explanation of why it failed;

* [`data`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Objects#data): if the request was successful, information provided in response to the request will be in here.  If the request was not successful, this will be null.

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

## Trying it out

Most applications will use an existing wrapper library in the language of your choice, but if you want to get into the detail of Oxide, it's important to familiarise yourself with the underlying API HTTP methods first - and there's no easier way to get started than by using Curl, so let's dive straight in and say hello to Snarl:

```
curl "http://localhost:8080/v2/"
```

Snarl responds with:

```
Welcome to the Oxide version 2 API!  Note that this API is in development and, as such, should only be used for testing purposes.  Find out more about Oxide here: https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-Developer-Guide
```

The first thing to note is that we're using Curl to talk to Snarl.  Curl usually comes installed by default on OS X and most mainstream Linux distributions.  If you're running Windows, you can [download it from here](https://curl.haxx.se/download.html).  We use Curl in this guide as it's an excellent way to show the raw request and response content.

The next thing to note is that we're talking to Snarl running on `localhost`, port 8080 but we could just as well be talking to it on a different server on the local network, or over the Internet.  See (here) for how to configure Oxide to listen on a particular port and [here](Oxide-HTTP-Advanced-Topics#listening-on-more-than-just-localhost) for how to get Windows to listen on more than just `localhost`.

Now we've proven that Snarl is listening, let's display a notification:

```
curl -H "Content-Type: application/json" "http://localhost:8080/v2/notifications" -d '{ "title": "Hello, world!" }'
```

```json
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

There's a bit going on here, so let's step through it...

Firstly, we're talking to the [`notifications`](https://github.com/fullphat/snarl_network_protocol/wiki/Oxide-API-Reference#notifications-1) Oxide endpoint and, because we want to create a notification, we need to `POST` the data to Snarl (this is implied using the `-d` Curl switch) and we need to set the `Content-Type` header to `application/json`.  Finally, we pass the following nugget of JSON in the request body to describe the notification we want:

```json
{
  "title": "Hello, world!"
}
```

Snarl responds with:

```json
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

And the following appears on screen:

![Motz Bazix](http://fullphat.net/docs/snphttp/hello_world_basic.png)

This generates probably one of the most simplest notifications you can create, but it shows just how easy it is to talk to Snarl.  Let's really crank things up a notch and change the icon:

```
curl -H "Content-Type: application/json" "http://localhost:8080/v2/notifications" -d '{ "title": "Hello, world!", "icon": "!misc-hammer" }'
```

Gives us this back from Snarl:

```json
{
  "meta": {
    "code": 201,
    "text": "Created"
  },
  "data": {
    "id": "2d381ea2-7002-48f5-8d0f-d25543b97a2d"
  }
}
```

And this on screen:

![L33t iconz](http://fullphat.net/docs/snphttp/hello_world_with_icon.png)

Note that Snarl returns a different `id` this time.  This is the notification's unique identifier and, as we just created a new notification, we've got a new identifier.



