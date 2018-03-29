
## `Commands`
Defines the various commands that can be issued as part of a [`SNP31Request`](libSnp-SNP31Request-Class).

```C#
public enum Commands
{
    Null,
    Invalid,
    Notify,
    Register,
    Forward,
    Subscribe,
    Unsubscribe
}
```



## `ConnectionStatus`
Indicates where in the connection establishment sequence we are.

```C#
public enum ConnectionStatus
{
    ResolvingHost,
    HostResolved,
    Connecting,
    Connected,
    Sending,
    Sent,
    WaitingForReply,
    ReplyReceived,
}
```

## `HashTypes`
Defines the hashing algorithms that can be used.

```C#
public enum HashTypes
{
    Invalid,
    None,
    MD5,
    SHA1,
    SHA256,
    SHA512,
}
```

## `Priority`
Standard priorities that NOTIFY and FORWARD requests can use.

```C#
public enum Priority : int
{
    Informational = -2,
    Low = -1,
    Normal = 0,
    High = 1,
    Important = 2
}
```


## `ResponseTypes`
Identifies what type of response a particular [`SNP31Response`](snpLib-SNP31-Response-Class) represents.

```C#
public enum ResponseTypes
{
    Null,
    Invalid,
    Success,
    Failed,
    Callback,
    Goodbye
}
```


## `StatusCodes`
Standard Snarl status codes.


## See Also
* [Overview](libSnp)
* [SNP31Request](libSnp-SNP31Request-Class)
* [SNP31Response](libSnp-SNP31Response-Class)
* [Enums](libSnp-Enums)

