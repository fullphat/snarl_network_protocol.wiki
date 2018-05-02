
## Used By

* [`POST` `/v2/apps`](Apps-Endpoints#post-apps)
* [`POST` `/v2/events/{AppId}`](x)

## Parameters

|Name|Type|Description|
|---------|----|-----------|
|`Id`|String|**Required.** The event identifier.|
|`Name`|String|The name of the event.|
|`Action`|String|The event's action.|
|`Enabled`|Bool|Whether the event should be enabled by default.|

## Example

```JSON
{
  "Id": "foo",
  "Name": "Event Foo",
}
```
