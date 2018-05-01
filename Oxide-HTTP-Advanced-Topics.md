# Authorisation

> ![Warning](http://fullphat.net/docs/icons/warning.png) _**Not currently implemented:** However, the hash algorithm, key hash and salt would be passed in the `oxide-authorisation` header of each request if the transport is password-protected.  This would use the same format as SNP 3.1._

### Example

```HTTP
oxide-auth-type: SHA256
oxide-auth-keyhash: 0000000000000000
oxide-auth-salt: 123456
```
