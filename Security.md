# Security
## 1. Password requirements: 
* 8 - 36 characters
At least:
* 1 capital letter
* 1 lower letter
* 1 special character

Password requirements are checked upon creation of a user.
Function **PasswordFollowsGuidelines** accepts string with password as an argument,
checks requirements and returns boolean true or false depending on whether requirements are met. 

## 2. Protection against brute force attacks

User is allowed to make 5 failed login attempts without any constrictions. Each unsuccessful attempt after 5th failed login requires waiting for 15 minutes before user is able to make an additional attempt. Successful login resets number of failed attempts. 

Unsuccessful attempts are documented in log system with a warning sign. 


## 3. Password encryption

All passwords stored in the database are encrypted (hash + salt).

A hashing algorithm grabs the user-input password and converts it into an indecipherable string. This is called a hashed password. Anyone who launches an attack on your database cannot make sense of it because hashing works only one way. This means that once a password is hashed, you can’t go back the other way around to convert it into plain text again.

Salt is a randomly generated, fixed-length value that is designed to be unique with each user password. Salt is appended with the current password string and fed into the hashing system to produce a newly hashed result every time a user creates a password. It provides protection against rainbow table attacks where an attacker can use a pre-built table of passwords mapped with their respective hash strings.

Hashing algorithms: HMACSHA256 <br/>
HMAC algorithm (RFC 2104) using the SHA-256 hash function (FIPS 180-4). <br/>
PBKDF2 iterations set to 10000. The added computational work makes password cracking much more difficult, and is known as key stretching.

Services/Cryptography/Hasher.cs

## 4. Token-based authentication
Token-based authentication is a protocol which allows users to verify their identity, and in return receive a unique access token. 

Token used in project: JSON Web Token (JWT) <br/>

JSON Web Tokens (JWTs) enable secure communication between two parties through an open industry standard, Request For Comments 7519 (RFC 7519). The data shared is verified by a digital signature using an algorithm and public and private key pairing, which ensures optimal security. Furthermore, if the data is sent via Hypertext Transfer Protocol (HTTP), then it is kept secure by encryption.

In order to authorize request a header with key "Authorization" and value "Bearer [token]" should be included. 

## 5. Authorized access to endpoints

User is not authorized to make requests requiring administrator privileges. Attempts would result in failure, returning client error status code 401 - unauthorized.

## 6. Protection of other users' data

User endpoints prevent access to other users' data. User ID is verified. In case where request targets user with user ID other then user's that is currently logged in, it results in failure, error code 403 - forbidden is returned and attempt is documented in log system with a warning sign. 