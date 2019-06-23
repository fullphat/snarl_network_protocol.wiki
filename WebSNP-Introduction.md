WebSNP (previously known as SNP/HTTP) allows for quick and easy access to the Snarl API via standard HTTP requests.  Many requests can be run directly from a browser, making WebSNP very easy to learn and troubleshoot.  It's also platform and location agnostic: so long as you can send an HTTP request, you can use it to access Snarl.

## Background

There are two varieties of WebSNP:

* [v0](SNP-HTTP-v0) - The original version, now considered deprecated;
* [v1](WebSNP-v1-reference) - Uses the same request format as v0, but returns responses formatted as JSON.  New applications should use this version; older applications should be migrated to V1.

There is also v2, a forthcoming RESTful implementation of WebSNP.

## Notable Features

* HTTP based so no special client or server infrastructure required
* Provides full access to the Snarl API
* Easy to learn and troubleshoot using a standard browser or (for example) [curl](https://curl.haxx.se)
* Supports request signing (authorisation) and encryption (requires Snarl R5.1 or later)

## Next Steps

This [short tutorial](Getting-Started-with-WebSNP) will get you up and running, and the [Reference Guide](WebSNP-v1-reference) provides more detail on the features available.
