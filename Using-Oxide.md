
## Applications

### Registering


### Deleting a registration


## Events

### Creating or Updating Events

## Notifications

### Displaying a Notification

Notifications are displayed by `POST`ing a completed `NotificationContent` object to the `\notifications` service using any of the following:

`POST` `/v2/notifications/[{AppId}[/{EventId}[/{Uid}]]]`

`AppId` and `EventId` identify the application and event class to use; `Uid` specifies a unique identifier to use for the notification.  While these are optional, specifying a `Uid` allows the notification to be subsequently updated or removed by the application.  Conversely, not specifying an application, event or unique identifier may prevent the notification from being displayed depending on how the end user has configured Snarl.

> _![warning](https://fullphat.net/docs/icons/warning.png) Generating a notification using only the service root should only be used for testing purposes._

> _![info](https://fullphat.net/docs/icons/info.png) Only one notification per event class may be displayed on screen at any one time; subsequent notifications within the same event class will cause the existing notification to change indicating there are other notifications._

![BBQ](https://fullphat.net/docs/dev/nest%20bbq.png)



### Updating a Notification

Create a notification with a specific `Uid` by `POST`ing to `/notifications/foo/bar/some_uid_here`.  To update the notification, `POST` again to the same endpoint.  Anything that was changed in the `NotificationContent` object will be updated (note only certain elements can be changed).

### Replacing a Notification

Similar to updating a notification, but include `UidToReplace` in the new `NotificationContent` object.  This will remove the existing notification; then display the new one.


### Specifying Icons

You can specify the icon to use in `NotificationContent->Icon`, or by setting specific `NotificationContent->Icons` entries.

> _![warning](http://fullphat.net/docs/icons/warning.png) Avoid setting both `NotificationContent->Icon` and `NotificationContent->Icons` entries as this can have unpredictable results._

Using `NotificationContent->Icon` remains the simplest way to specify an icon, and has the added benefit that Snarl will decode the icon type provided and automatically assign other icon types where possible.  

You should use a prefix to indicate what type of icon is being provided.  Prefixed icons take the form `prefix:data`, with the following being valid prefixes:

|Prefix|Data|Example
|---|---|---|
|`Base64`|Base64-encoded image data|`SGVsbG8gTXIgUm9ib3Q=`|
|`Encoded`|Specially encoded image data|This is retained for compatibility with earlier versions of the Snarl API but is considered deprecated|
|`File`|Path to image file|`file:c:\foo\bar\icons\hotdog.png`|
|`Stock`|Standard Snarl stock icon|`stock:misc-cheeseburger`|
|`Url`|Url to the icon image to use.  Recommended to use PNG icons.|`url:https://cs30.ecorp.net/elliot/backdoor/robot.png`|

If no prefix is provided, Snarl will attempt to infer the correct type from the information provided.  This is provided for backwards compatibility only however; applications should be modified to use the above prefixes.

If specifying icons using `NotificationContent->Icons` the prefix should not be included.

#### Examples

Use the stock `misc-chair` icon:

```JSON
{
  "icon": "stock:misc-chair"
}
```

Use the `misc-chair` stock icon, but also supply a Url-based icon alternative:

```JSON
{
  "icons":
    {
      "stock": "misc-chair",
      "url": "https://cs30.ecorp.net/icons/chair.png"
    }
}
```



### Callbacks




