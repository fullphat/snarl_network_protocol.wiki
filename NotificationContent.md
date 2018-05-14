
## Used By

* [`POST` `/v2/apps`](Apps-Endpoints#post-apps)

## Parameters

```JSON
{
  string Title = null;
  string Text = null;
  string Icon = null;
  Icons Icons = null;
  string UidToReplace = null;
  Nullable<bool> Sticky = null;
  Nullable<int> Priority = null;
  string Sound = null;
  Callbacks Callbacks = null;
  string CallbackButtonLabel = null;
  Nullable<int> ReplyPort = null;
  Nullable<DateTime> ScheduledFor = null;
  Dictionary<string, string> Data = null;
  Dictionary<string, string> Headers = null;
}
```



|Name|Type|Description|
|---------|----|-----------|
|`AppId`|String|**Required.** The application identifier.|
|`Title`|String|**Required.** The name of the application.|
|`ConfigurationUrl`|String|URL to the application's configuration page, if it supports this feature.|
|`Description`|String|Provides more information about the application.|
|`Events`|List|List of [`EventContent`](EventContent-Oxide-Object) objects that specify event classes to be added.|
|`Icon`|String|Specifies the icon to use.  Can be a URL, file path, or stock icon.|
|`Version`|String|Free-form string that indicates the version number of the application.|

## Example

```JSON
{
  "AppId": "foo",
  "Title": "App Foo",
  "Icon": "!misc-chair",
  "Description": "This is application Foo",
  "Version": "6.1.2.3.foo",
}
```
