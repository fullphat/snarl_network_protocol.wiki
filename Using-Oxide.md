
## Applications

### Registering


### Deleting a registration


## Events

### Creating or Updating Events

## Notifications

### Displaying a Notification

Notifications are displayed by `POST`ing a completed `NotificationContent` object to the `\notifications` service.


### Updating a Notification

Create a notification with a specific `Uid` by `POST`ing to `/notifications/foo/bar/some_uid_here`.  To update the notification, `POST` again to the same endpoint.  Anything that was changed in the `NotificationContent` object will be updated (note only certain elements can be changed).

### Replacing a Notification

Similar to updating a notification, but include `UidToReplace` in the new `NotificationContent` object.  This will remove the existing notification; then display the new one.


### Specifying Icons

You can specify the icon to use by setting `NotificationContent->Icon`, or by setting specific `NotificationContent->Icons` entries.

> _![warning](http://fullphat.net/docs/icons/warning.png) Avoid setting both `NotificationContent->Icon` and `NotificationContent->Icons` entries as this can have unpredictable results._

Providing an icon via `NotificationContent->Icon` remains the simplest way to provide an icon and has the added benefit that Snarl will decode the icon type provided and automatically assign other icon types where possible.  

You should use a prefix to indicate what type of icon is being provided.  Prefixed icons take the form:

`prefix:data`

With the following being valid prefixes:

|Prefix|Data|Example
|---|---|---|
|`Base64`|Base64-encoded image data|`SGVsbG8gTXIgUm9ib3Q=`|
|`Encoded`|Specially encoded image data|This is retained for compatibility with earlier versions of the Snarl API but is considered deprecated|
|`File`|Path to image file|`file:c:\foo\bar\icons\hotdog.png`|
|`Stock`|Standard Snarl stock icon|`stock:misc-cheeseburger`|
|`Url`|Url to the icon image to use.  Recommended to use PNG icons.|`url:https://cs30.ecorp.net/elliot/backdoor/robot.png`|

> _![info](http://fullphat.net/docs/icons/info.png) The legacy icon formats remain supported but are considered deprecated now._

If specifying icons using `NotificationContent->Icons` the prefix should not be included.

#### Example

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




