
## Used By

* [`POST /v2/apps`](x)

## Required Parameters

|Name|Type|Description|
|---------|----|-----------|
|`AppId`|String|The application identifier|
|`Title`|String|The name of the application|

## Optional Parameters

|Name|Type|Description|
|---------|----|-----------|
|`ConfigurationUrl`|String|URL to the application's configuration page, if it supports this feature.|
|`Description`|String|Provides more information about the application.|
|`Events`|List|List of [`EventContent`](x) objects to be added.|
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
