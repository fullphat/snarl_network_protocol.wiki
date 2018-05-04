> ![Warning](http://fullphat.net/docs/icons/warning.png) _**This is provisional documentation.**_
> _Applications should not attempt to implement any features listed in this document, other than for development or testing purposes.  The documentation is provided for open access to encourage interest in forthcoming features and to solicit feedback and suggestions. It is therefore provided "as is" and is subject to ongoing change and revision._

## Proposed Specification

### Definitions

There is no unified view on how RESTful APIs should present themselves, although there is a general set of rules which many adhere to, either fully or to a greater extent.  Below are key definitions used within Oxide:

#### Endpoints

An Oxide endpoint is a URI path without any query parameters:

`/this/is/an/endpoint`  
`/this/is/also/an/endpoint`

#### Services

The Oxide API provides access to a number of services that handle certain features.  Just as a company may have Finance, Payroll and Distribution departments, Oxide provides access to Snarl's registrations, notifications and other features.

A service is the first element in the URI path after the base `v2` element.  Each endpoint has a service as its root; an endpoint may also just be a service.  These are hypothetical endpoints of the 'foo' service:

`/foo/resources/23`  
`/foo/targets/today`  
`/foo`


### Managing Resources

#### Creating New Resources

There are a number of permutations here, with no right answer:

##### Option 1: Hierarchical

This option is the most structured, and the first that springs to mind when defining how resources are created.  Resources are structured in a tree-like approach such that the root contains all application registrations, each application registration contains event classes, and each event class contains notifications.

However, this quickly results in a complex request structure.

To register an application:

`POST` `/v2/registrations/` `{ ... }`

To add an event class to application 'foo':

`POST` `/v2/registrations/foo` `{ ... }`

To create a notification for application 'foo' and event 'bar':

`POST` `/v2/registrations/foo/events/bar` `{ ... }`


##### Option 2: Service-oriented












