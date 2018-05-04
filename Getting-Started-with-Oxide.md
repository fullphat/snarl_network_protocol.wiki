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










