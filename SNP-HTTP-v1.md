SNP/HTTP v1 is a revised implementation of [v0](SNP-HTTP-V0) which returns a JSON-formatted response, but uses the same request format as v0.  This should make migration from v0 to v1 very straightforward for most applications: only those applications which process the response will need some modification.

## Request Format

The request format of SNP/HTTP v1 is identical to that of v0.  To modify your application to use SNP/HTTP V1, rather than using an endpoint of `/`, use the endpoint `/v1/`.  For example:

v0 request:

`/notify?title=Hello%20World%21&text=This%20is%20a%20test`

Equivalent V1 request:

`/v1/notify?title=Hello%20World%21&text=This%20is%20a%20test`

## Response Format

SNP/HTTP v1 returns a response formatted as JSON.  An example response looks like this:

```JSON
{
  "Meta": {
    "Success": false,
    "Code": 102,
    "Text": "UnknownCommand",
    "Message": "",
    "Host": "cs30",
    "Server": "Snarl 5.1.0"
  },
  "Content": null
}
```

Every response contains two objects: `Meta` and `Content`.  `Meta` will always be provided and indicates whether the request succeeded or not; `Content` will only be provided if the request succeeded, otherwise it will be `null`.

### Meta Object

The `Meta` object contains information about the response, specifically whether it was successful or not.

| Property| Type | Value  |
| ------------- |:-------------:| -----|
| `Success` | bool | `true` if the request was successful; `false` otherwise |
| `Code` | int | The status code in number form |
| `Text` | string | The status code in text form |
| `Message` | string | Further information relevant to the response |
| `Host` | string | The hostname the server is running on |
| `Server` | string | The name and version of the server |


### Content Object

if the request was successful, the `Content` object will contain a single `Value` integer field which will contain a value relevant to the request.  If the request was not successful, `Content` will be `null`:

```JSON
{
  "Meta": {
    "Success": true,
    "Code": 252,
    "Text": "Created",
    "Message": "Notification created",
    "Host": "cs30",
    "Server": "Snarl 5.1.0"
  },
  "Content": {
    "Value": 456
  }
}
```


### Success

A successful request returns a single "success" object containing the following parameters:

id: a request-specific identification number, or zero if none exists.
Example

{
  "success": {
    "id": 528
  }
}


Failure
A failed request returns a single "failed" object containing the following parameters:

error_number: the error code as an integer
error_text: the error as human-readable text
hint: further explanation of what went wrong
Example

```
{
  "failed": {
    "error_number": 102,
    "error_text": "UnknownCommand",
    "hint": ""
  }
}
```