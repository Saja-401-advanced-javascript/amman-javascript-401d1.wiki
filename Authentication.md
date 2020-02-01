## User Modeling
 When a user provides an applications with sensitive information, they are trusting that it will not be leaked or misused. This means that it is a developers responsibility to store that information responsibly.

User models that have sensitive data that should NEVER be sent to client applications. If your application requires that users be able to read each others personal information, create a second Profile model to hold that data and strictly limit access to the Profile model. Safely using a second model will ensure that no users will accidentally (or maliciously) get access to sensitive information.

## Cryptography
Cryptography is the science which studies methods for encoding messages so that they can be read only by a person who knows the secret information required for decoding, called the key
**cryptanalysis**, the science of decoding encrypted messages without possessing the proper key, and has several other branches.

### Cryptographic Hash Algorithms
 takes a piece of data and produces a hash that is deliberately difficult to reverse. 

Hash algorithms are often used for checking the integrity of data.

When the user needs to login, they can resend their password and the server can hash the login password using the same hash algorithm. The server can then compare the hashed login password with previously stored hashed password to determine if the user should be authenticated.

###  Cryptographic Cypher Algorithms
 takes a piece of data and a key and produces encrypted data. Later the encrypted data can be reversed into the original data by decrypting it using the same key.

### Basic Authorization
 is a common method used to send a username and password in an HTTP request. The username and password are joined with a ‘:’ then “base64 encoded” and placed after the string ‘Basic ‘. The resulting string is set to the value of an Authorization header.
