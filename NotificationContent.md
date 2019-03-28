
## Used By

* [`POST` `/v2/apps`](Apps-Endpoints#post-apps)

## Syntax

```JSON
{
  "AppId": null,
  "EventId": null,
  "Title": null,
  "Text": null,
  "SubText": null,
  "Icons": {
    "Stock": null,
    "File": null,
    "Encoded": null,
    "App": null,
    "Resource": null,
    "Url": null,
    "Base64": null
  },
  "Priority": null,
  "Sticky": null,
  "CallbackButtonLabel": null,
  "Callbacks": {
    "OnInvoked": "",
    "OnExpired": "",
    "OnDismissed": "",
    "OnSnoozed": ""
  },
  "Sound": null,
  "Uid": null,
  "DisplayMode": 0,
  "ScheduledFor": "2019-03-28T14:44:57.609033+00:00",
  "ReplyPort": null,
  "Options": [],
  "Headers": {},
  "Data": {}
}
```

## Properties

```C#
        public string AppId = null;
        public string EventId = null;

        public string Title = null;
        public string Text = null;
        public string SubText = null;
        public readonly Icons Icons = new Icons();
        public Nullable<NotificationPriority> Priority = null;
        public Nullable<bool> Sticky = null;
        public string CallbackButtonLabel = null;
        public readonly Callbacks Callbacks = new Callbacks();
        public string Sound = null;
        public string Uid = null;
        public NotificationDisplayMode DisplayMode = NotificationDisplayMode.Normal;
        public DateTime ScheduledFor = DateTime.Now;
        public MessagePort ReplyPort = null;
        public readonly List<Option> Options = new List<Option>();
        public readonly Dictionary<string, string> Headers = new Dictionary<string, string>();
        public readonly Dictionary<string, string> Data = new Dictionary<string, string>();
```

```C#
    public enum NotificationDisplayMode
    {
        Normal,
        Replace,
        Update,
        Merge
    }
```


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