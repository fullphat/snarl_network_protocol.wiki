
# Subscription Servers

## What is a Subscription Server?


## Accepting Subscriptions
The server should support both `reply-port` subscriptions and `forward-to` subscriptions, however it may choose to only support one of these types.  It should respond to requests it doesn't support with a `xxxxx` `FAILED` response.

Servers should also reject requests which supply both a `reply-port` and a `forward-to` value as this is considered ambiguous and therefore an error.  The server should respond with a `xxxxx` `FAILED` message in this instance.

## Managing Subscribers
Subscribers should be tracked when they appear and disappear.  The `uid` value should be used to identify a subscriber, especially in terms of detecting (and rejecting) duplicate subscriptions or unsubscriptions, which should be responded to with an error.

## Housekeeping
A server may need to stop serving notifications (for example, it may need to restart after updating).  In this instance it _must_ notify any existing subscribers that it is stopping by issuing a `GOODBYE` response to each connected subscriber.  The `GOODBYE` response must be sent to the `reply-port` or `forward-to` URL and must include the `uid` included in the individual subscription.