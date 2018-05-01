## `POST` /events/{AppId}
Adds one or more events to the application specified by `:appId`.  If a particular event exists, it will be updated with any new information provided.

### Parameters

|Name|Status|Description|
|----|------|-----------|
|`AppId`|Required|Application identifier.|

### Data Arguments

|Name|Status|Description|
|----|------|-----------|
|`events`|Required|A completed [`events`](#events) object containing the event classes to add or update.|

### Response

Returns `200` if all events were added or updated successfully, or one of the following errors:

|Status Code|Likely cause|
|-----------|-----------|
|`400`|Incorrectly formatted data or at least one `event` object missing an `event-id` parameter|
|`401`|Transport authentication or application password protection mismatch|
|`404`|Application `:appId` not registered|

Note that any classes that were added will remain, but processing of further events will stop.

### Example

**`curl -H "Content-Type: application/json" "http://192.168.1.110:8080/v2/events/app" -d '{ "events": [ { "event-id": "foo", "name": "Event Foo" } ] }'`**

    {
      "success": {}
    }