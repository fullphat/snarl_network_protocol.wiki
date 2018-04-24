
## Overview

This library provides low-level access to SNP 3.1 requests, responses and signals.  By "low level", we mean that these objects allow you to translate a stream of bytes received by a socket into a viable SNP 3.1 message which can then be queried and modified.  The objects also allow new SNP 3.1 messages to be created and dispatched.

### Use Cases

* For tools which want to be able to translate an ASCII string into a SNP 3.1 request (e.g. a variant of `heySnarl` that uses SNP 3.1)
* For applications wishing to receive and process SNP 3.1 requests
* For applications wishing to issue SNP 3.1 signals

## Objects

### SNP31Request

#### Constructor

```C#
SNP31Request()
SNP31Request(Action action)
SNP31Request(string message)
```

#### Properties

|Name|Type|Description|
|---|---|---|

#### Methods

#### Events
None


### SNP31Response

#### Constructor

```C#
SNP31Response()
SNP31Response(ResponseTypes type, SnarlStatusCode statusCode)
SNP31Response(string message)
```

#### Properties

|Name|Type|Description|
|---|---|---|

#### Methods

#### Events
None

### SNP31Signal

#### Constructor

```C#
SNP31Signal()
SNP31Signal(SignalTypes type)
SNP31Signal(SignalTypes type, SnarlStatusCode statusCode)
```

#### Properties

|Name|Type|Description|
|---|---|---|

#### Methods

#### Events
None



