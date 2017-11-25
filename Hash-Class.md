# Hash Class  

## Role  

The ProtocoleChooseTrent use need a solid hashing method. For this we create a Class protocol which can generate salt calculate a hash and verify if hash and number match.  

## Implementation

We have implement 3 method :  
* calculateHash which calculate the Hash of a number with his salt  
* verifyPassword which verify that Hash of a number with his salt match with a number (or password)  
* generateSalt which generate random salt  
* Other method are for test.

