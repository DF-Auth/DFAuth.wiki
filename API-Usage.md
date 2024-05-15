
## Sending the user to the login page
Sending the user to the login page is as simple as redirecting them to `https://dfauth.alignedcookie88.com/auth?redirect=<your-login-endpoint>`. Your login endpoint should accept the `token` argument.

## Receiving the user info from the token
Send a get request to `https://dfauth.alignedcookie88.com/api/get_token/<token>`, it returns a JSON response similar to this:
```json
{
  "username": "AlignedCookie88",
  "uuid": "5cbca632-07d4-4490-ae4d-813c21a8a7f1",
  "ip": "XX.XX.XX.XX"
}
```