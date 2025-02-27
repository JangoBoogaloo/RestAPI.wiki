## SSL - Secure Socket Layer
* Data encryption when data leaves client & server
* Use HTTPS

## Signed URLs
* gives third parties limited access to a specific resource for a brief period of time
* e.g. HMAC

## Status Code
* `401` Unauthorized (un-authenticate)
* `403` Forbidden (no authority to perform the action, lack of permission)

## `Token-based Auth`
1. `username + password` => SignIn API
2. `SignIn API` => `user-token`
3. API call include `user-token`
4. Server check `user-token`

e.g. JWT - JSON Web Token

## Firewall
Only allow specific IP address access
