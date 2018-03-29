A drop-in Snarl Network Protocol library for .net applications.

### Installing
You can download the latest version [here](https://sourceforge.net/projects/snarlwin/files/SNP/Libraries/C%23/libSnp/).  After that, it's simply a case of referencing the dll in your .net application.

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

SNP requests are encapsulated in the [`SNP31Request`](libSnp-SNP31Request-Class) class.  You don't create a new `SNP31Request` however; instead you ask for a specific pre-populated request from the `SNP31` class.  Once you have your request, you can simply issue it, or you can customise certain aspects of it.

A SNP request is issued by calling is [`SendTo()`](libSnp-SNP31Request-Class#sendto) method.  This returns a [`SNP31Response`](libSnp-SNP31Response-Class) that indicates whether the request was sent successfully or not.  If the request failed, you can find out why by interrogating the `StatusCode` and `Reason` properties.  You're free to send the same request multiple times.

### Objects

* [Enums](libSnp-Enums)
* [`Lib` class](libSnp-Lib-Class)
* [`SNP31` class](libSnp-SNP31-Class)
* [`SNP31Request` class](libSnp-SNP31Request-Class)
* [`SNP31Response` class](libSnp-SNP31Response-Class)

### Protocols Supported
Currently only SNP 3.1 is supported.  Other protocols may be added over time.

### Examples
This repository contains a number of libSnp examples, [Chat-o-licious!](https://sourceforge.net/projects/snarlwin/files/SNP/Demos/Chat-o-licious/) and [CommandLineSender](https://sourceforge.net/projects/snarlwin/files/SNP/Demos/CommandLineSender/) being two.