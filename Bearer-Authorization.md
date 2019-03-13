**# JSON Web Tokens**
an open standard that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. Can be signed using a secret.
_Signed Tokens_ can verify the integrity of the claims contained within it.
_Encrypted Tokens_ hide claims within them from other parties.
**JSON Web Tokens can be used for**:
* authorization - Once the user is logged in, each subsequent request will include the JWT, allowing the user to access routes, services, and resources that are permitted with that token.
* information Exchange - JWT's are a good way to send info securely between two parties.Because JWTs can be signed—for example, using public/private key pairs—you can be sure the senders are who they say they are. Additionally, as the signature is calculated using the header and the payload, you can also verify that the content hasn't been tampered with.
**JSON Web Token Structure**
1. Header - typically has two parts... the type of token and the signing algorithm being used (HMAC SHA256 or RSA)
2. Payload - contains the claim. Claims are statements about the entity (usually the user) and additional data. There are three kinds of claims: _registered, public and private_. _**Registered**_: These are a set of predefined claims which are not mandatory but recommended, to provide a set of useful, interoperable claims. Some of them are: iss (issuer), exp (expiration time), sub (subject), aud (audience), and others. _**Public**_ These can be defined at will by those using JWTs. But to avoid collisions they should be defined in the IANA JSON Web Token Registry or be defined as a URI that contains a collision resistant namespace._** Private**_ These are the custom claims created to share information between parties that agree on using them and are neither registered or public claims. 
3.Signature - To create the signature part you have to take the encoded header, the encoded payload, a secret, the algorithm specified in the header, and sign that. The signature is used to verify the message wasn't changed along the way, and, in the case of tokens signed with a private key, it can also verify that the sender of the JWT is who it says it is.
Once this process is over, the output is three Base64-URL strings separated by dots that can be easily passed in HTML and HTTP environments, while being more compact when compared to XML-based standards such as SAML.
You can practice decoding with this: http://jwt.io/
**How Do JSON Web Tokens Work?**
In authentication, when the user successfully logs in using their credentials, a JSON Web Token will be returned. Since tokens are credentials, great care must be taken to prevent security issues. In general, you should not keep tokens longer than required.

Whenever the user wants to access a protected route or resource, the user agent should send the JWT, typically in the Authorization header using the Bearer schema. The content of the header should look like the following:

Authorization: Bearer <token>
This can be, in certain cases, a stateless authorization mechanism. The server's protected routes will check for a valid JWT in the Authorization header, and if it's present, the user will be allowed to access protected resources. If the JWT contains the necessary data, the need to query the database for certain operations may be reduced, though this may not always be the case.

If the token is sent in the Authorization header, Cross-Origin Resource Sharing (CORS) won't be an issue as it doesn't use cookies.

**Why Use JSON Web Tokens**
Less Verbose than XML
A good choice to be passed in HTML and HTTP environments
Can use public AND private key pairs
JSON parsers are common in most programming languages 


