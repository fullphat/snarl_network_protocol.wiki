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