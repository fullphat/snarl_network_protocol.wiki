> ![Warning](http://fullphat.net/docs/icons/warning.png) _**This is provisional documentation.**_
> _Applications should not attempt to implement any features listed in this document, other than for development or testing purposes.  The documentation is provided for open access to encourage interest in forthcoming features and to solicit feedback and suggestions. It is therefore provided "as is" and is subject to ongoing change and revision._

## Purpose

This document is intended to define Version 2 of the Oxide API (previously known as SNP/HTTP).  The intention is to create a more usable and extensible protocol that adheres to industry standards, as defined in Key Principles below.


## Key Principles

* Adopt a RESTful approach
* Support authorisation
* Support secure transmission
* Define standard request and response objects
* Use JSON as the mechanism of choice for passing data back and forth
* Provide the ability to retrieve information from Snarl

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

## Definitions

There is no unified view on how RESTful APIs should present themselves, although there is a general set of rules which many adhere to, either fully or to a greater extent.  Below are key definitions used within Oxide:

### Endpoints

An Oxide endpoint is a URI path without any query parameters:

`/this/is/an/endpoint`  
`/this/is/also/an/endpoint`

### Services

The Oxide API provides access to a number of services that handle certain features.  Just as a company may have Finance, Payroll and Distribution departments, Oxide provides access to Snarl's registrations, notifications and other features.

A service is the first element in the URI path after the base `v2` element.  Each endpoint has a service as its root; an endpoint may also just be a service.  These are hypothetical endpoints of the 'foo' service:

`/foo/resources/23`  
`/foo/targets/today`  
`/foo`


## Managing Resources

### Creating New Resources

There are two different approaches here:

#### Option 1: Hierarchical
This option is the most structured, and the first that springs to mind when defining how resources might be managed, as it follows a traditional root/tree/branch approach.  Resources are structured such that the root contains all application registrations, each application registration contains event classes, and each event class contains notifications.

While this initially appears to be a sensible approach, it quickly results in a complex request structure, with requests fanning out from a single point, as follows:

To register an application:

`POST` `/v2/registrations/` `{ ... }`

To add an event class to application 'foo':

`POST` `/v2/registrations/foo` `{ ... }`

To create a notification for application 'foo' and event 'bar':

`POST` `/v2/registrations/foo/events/bar` `{ ... }`

As can be seen, although registering an application is very simple, creating a notification (undoubtedly the more common action) requires a long URI which also loses the context of the request as each request appears to be `POST`ing (creating) something against `registrations`.

#### Option 2: Service-oriented (Preferred)

While less intuitive, a service-oriented approach lends itself better.  This approach defines a number of 'services' which form the root of the URI after the version identifier.  Currently proposed services are:

* Registrations
* Events
* Notifications

From here, a logical approach can still be taken - for example, `POST`ing a request to `/registrations` will create a registration; `POST`ing a request to `/notifications` will create a notification.  `POST`ing a request to `/notifications/foo/bar` will create a notification for application 'foo' using event 'bar'.  The following table expands on this:

|Service|`POST`|`GET`|`DELETE`|
|---|---|---|---|
|Registrations|Creates or updates and existing app registration|Retreives all registered applications, or information about a single application|Unregisters an application|
|Events||||
|Notifications|||







