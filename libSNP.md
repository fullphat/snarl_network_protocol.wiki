## libSNP
A drop-in Snarl Network Protocol library for .net applications.

### Installing
You can download the latest version [here]().  After that, simply reference the dll in your .net application.

### Objects

* [Enums](snpLib-Enums)
* [Lib Class](snpLib-Lib-Class)
* [SNP31 Class](snpLib-SNP31-Class)
* [SNP31Request Class](snpLib-SNP31-Request-Class)
* [SNP31Response Class](snpLib-SNP31-Response-Class)

### Usage

Using this library is very simple:

```c#
SNP31Request registerMsg = SNP31.RegisterRequest(APPID, APPPWD, APPNAME, "");
SNP31Response registerReply = registerMsg.SendTo(host, port);
```

* Create SNP31Request
* Action it by calling `SendTo()`
* This returns a SNP31Response

### Protocols Supported

* Currently only SNP 3.1

### Examples

