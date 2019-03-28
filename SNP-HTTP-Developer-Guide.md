# Introduction

SNP/HTTP allows for quick and easy access to the Snarl API via standard HTTP requests.  Many requests can be run directly from a browser, making SNP/HTTP very easy to learn and troubleshoot.  It's also platform-agnostic: so long as you can send an HTTP request, you can access Snarl.

## Background

There are three varieties of SNP/HTTP:

* [v0](SNP-HTTP-v0) - The original version of SNP/HTTP, now considered deprecated
* [v1](SNP-HTTP-v1) - A hybrid implementation of SNP/HTTP that uses the same request format as v0, but returns responses using a richer format similar to that of what is proposed for v2.  This is the preferred version to use if you already have an application using the v0 variant
* v2 - A forthcoming RESTFul implementation of SNP/HTTP that uses JSON for both requests and responses.  This is the preferred version to use if you're looking to develop Snarl support for your application.  See the V2 API and Developer Guide for more details


