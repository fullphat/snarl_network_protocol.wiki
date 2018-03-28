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

```C#
SNP31Request registerMsg = SNP31.RegisterRequest(APPID, APPPWD, APPNAME, "");
SNP31Response registerReply = registerMsg.SendTo(host, port);
```

Or, in a single line:

```C#
SNP31Response registerReply = SNP31.RegisterRequest(APPID, APPPWD, APPNAME, "").SendTo(host, port);
```


SNP requests are encapsulated in the `SNP31Request` class.  You don't create a new `SNP31Request` however; instead you ask for a specific pre-populated request from the `SNP31` class.  Once you have your request, you can simply issue it, or you can customise certain aspects of it.

* Create SNP31Request
* Action it by calling `SendTo()`
* This returns a SNP31Response

### Protocols Supported

* Currently only SNP 3.1

### Examples
