# Hash Class  

## Role  

The ProtocoleChooseTrent use need a solid hashing method. For this we create a Class protocol which can generate salt calculate a hash and verify if hash and number match.  

## Implementation

We have implement 3 method :  
* calculateHash which calculate the Hash of a number with his salt  
* verifyPassword which verify that Hash of a number with his salt match with a number (or password).This method use comparePasswords which compare two hash.
* generateSalt which generate random salt 
* Other method are for test.

## Upgrade  

We use the protocol SHA-512 for the hashing method that is the best protocol and no "collision" for this moment. But if one day collision are find thats make the protocol HS we can easily change the protocol, we just need to change ALGORITHM = "SHA-512" by the new version of SHA ( o r change the "classe digeste ).  
If you want to securise more the hasing you can up the number of ITERATIONS.

