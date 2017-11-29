# Hash Class  

## Role  

The ProtocoleChooseTrent use need a solid hashing method. For this we create the protocol Class, which can generate salt, calculate the hash and check that the hash and number are coincide..

## Implementation

We have to implement 3 method :  
* CalculateHash which calculate the Hash of the number with his salt.  
* VerifyPassword which verify that Hash of the number with his salt coincide with this number (or password).This method use comparePasswords which compares two hash.
* GenerateSalt which generates random salt. 
* Other method are for test.

## Upgrade  

We use the protocol SHA-512 for the hashing method, it's one of the best protocols and no "collision" for this moment. But But if one day collision will be find, that make the protocol HS, we can easily change the protocol, we need just to change ALGORITHM = "SHA-512" by the new version of SHA ( or change the "classe digeste" ).  
If you want protect more this hashing you can increase the number of iterations(ITERATIONS) and the size of salt (SALT_SIZE).
