# Welcome to the SigmaSXP wiki.
## Protocol for choose the trent
### Principle
We have N Users who want to sign the contract together. At first, they need to choose TTP and after they will use the following protocol.  
Participants of the contract initialize the table with all users connected who don't participate to this contract.  
- Every participant choose a random number and random sel.  
- Then they hash own random number with the  Hashage class which uses the SHA 512 and send the hash of the number.  
- When they all have received all number they send a message for say that they have all received.  
- After they send the salt and the number that it was hashed.  
- They verify that every hash number received fits well with  number + salt received by the same user.  
- After we calcul :  
   for  Num ∈ [numbers received] (Σ(Num mod (size of possible TTP table)) mod (size of possible TTP table).  
- For the end they send the result for verify they have all the same and initialise the ttp with this number that match with the TTP.   
