**1. Password requirements:**  
* 8 - 36 characters
At least:
* 1 capital letter
* 1 lower letter
* 1 special character

Password requirements are checked upon creation of a user.
Function **PasswordFollowsGuidelines** accepts string with password as an argument,
checks requirements and returns boolean true or false depending on whether requirements are met. 

**2. Password encryption**

All passwords stored in the database are encrypted (hash + salt).

A hashing algorithm grabs the user-input password and converts it into an indecipherable string. This is called a hashed password. Anyone who launches an attack on your database cannot make sense of it because hashing works only one way. This means that once a password is hashed, you can’t go back the other way around to convert it into plain text again.

Salt is a randomly generated, fixed-length value that is designed to be unique with each user password. Salt is appended with the current password string and fed into the hashing system to produce a newly hashed result every time a user creates a password. It provides protection against rainbow table attacks where an attacker can use a pre-built table of passwords mapped with their respective hash strings.

Hashing algorithms: HMACSHA256 <br/>
HMAC algorithm (RFC 2104) using the SHA-256 hash function (FIPS 180-4). <br/>
PBKDF2 iterations set to 10000. The added computational work makes password cracking much more difficult, and is known as key stretching.

Services/Cryptography/Hasher.cs