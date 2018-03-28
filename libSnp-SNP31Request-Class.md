## Synopsis
Wraps a [Snarl Network Protocol 3.1 request](SNP-3.1#request-structure). This class cannot be created natively; instead it is returned in response to the various `SNP31.xRequest()` methods.

## Properties

|Name|Type|Description|
|----|----|-----------|
|Command|`Commands`|The type of request.  See the [`Commands`](libSnp-enums#Commands) enum.|

## Methods

### SendTo()

#### Syntax

```C#
public SNP31Response SendTo(string host, int port)
public SNP31Response SendTo(IPAddress ipAddress, int port)
public SNP31Response SendTo(IPEndPoint endPoint)
```

#### Arguments

|Name|Description|
|----|-----------|
|`host`|The name or IP address (in IPv4 dotted format) of the server to send the request to.|
|`port`|The port number to send the request to.|
|`ipAddress`|A completed [`IPAddress`](https://msdn.microsoft.com/en-us/library/system.net.ipaddress(v=vs.110).aspx) object to send the request to.|
|`endPoint`|A completed [`IPEndPoint`](https://msdn.microsoft.com/en-us/library/system.net.ipendpoint(v=vs.110).aspx) object to send the request to.|

#### Return Value
Returns a completed [SNP31Response](libSnp-SNP31Response-Class) that contains the result of the request.


## See Also
* [Overview](libSnp)
* [SNP31Response](libSnp-SNP31Response-Class)
* [Enums](libSnp-Enums)