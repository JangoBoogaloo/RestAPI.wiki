## SSL - Secure Socket Layer
* Data encryption when data leaves client & server
* Use HTTPS

## Signed URLs
* gives third parties limited access to a specific resource for a brief period of time
* e.g. HMAC

## Status Code
* `401` Unauthorized
* `403` Forbidden

## Password-based Auth (HTTP Based) vs `Token-based Auth`

### `Token-based Auth`
1. `username + password` => SignIn API
2. `SignIn API` => `user-token`
3. API call include `user-token`
4. Server check `user-token`

e.g. JWT - JSON Web Token