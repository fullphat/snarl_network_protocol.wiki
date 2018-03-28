
## `Commands`
Defines the various commands that can be issued as part of a [`SNP31Request`](snpLib-SNP31-Request-Class).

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
* [SNP31Request](libSnp-SNP31-Request-Class)
* [SNP31Response](libSnp-SNP31-Response-Class)
* [Enums](libSnp-Enums)

