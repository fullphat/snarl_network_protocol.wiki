
## Handling Subscribers

A server may need to stop serving notifications (for example, it may need to restart after updating).  In this instance it _must_ notify any existing subscribers that it is stopping by issuing a `GOODBYE` response to each connected subscriber.  The `GOODBYE` response must be sent to the `reply-port` or `forward-to` URL and must include the `uid` included in the individual subscription.