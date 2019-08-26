When we need to authenticate a user requesting access to a resource path on an API, we do so using a variety of authentication methods using tokens. By 'signing in' with correct credentials, the authentication server returns a token that can be sent along with further requests that will be recognized by the server allowing access to protected resources.

JSON web tokens are used for this purpose. They are made up of three parts: the header, the payload and a signature.

The header is an object made up of an algorithm method and type of token used (JSON Web Token). The object is then base64Url encoded.
The payload is an object that contains info about the user. The object is then base64Url encoded.
The signature takes the algorithm method specified in the header, strings together the encrypted header and payload, takes a secret, and "signs" the whole thing. This makes up the token - the encrypted header, payload and signature separated by dots.