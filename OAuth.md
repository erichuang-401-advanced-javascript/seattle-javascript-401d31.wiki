OAuth is a pretty involved process:
A client sends a request to the API's OAuth server sending credentials.
The OAuth server returns a code, which our auth server should send back to the OAuth server to exchange for an access_token.
Our auth server can now use this token to use the API.