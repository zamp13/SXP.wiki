# Welcome to the SigmaSXP wiki.
## Protocol for choose the trent
### Role
We have N Users who want to sign the contract together. At first, they need to choose TTP and after they will use the following protocol.  
Participants of the contract initialize the table with all users connected who don't participate to this contract.  
- Every participant choose a random number and random sel.  
- Then they hash own random number with the [Hash class](https://github.com/zamp13/SXP/wiki/Hash-Class) which uses the SHA 512 and send the hash of the number.  
- When they all have received all number they send a message for say that they have all received.  
- After they send the salt and the number that it was hashed.  
- They verify that every hash number received fits well with  number + salt received by the same user.
- After we calcul :  
   for  Num ∈ [numbers received] (Σ(Num mod (size of possible TTP table)) mod (size of possible TTP table).  
- For the end they send the result for verify they have all the same and initialise the ttp with this number that match with the TTP.   
### Implementation  

At first for the implementation we created the class specifying the structure ([InfoChooseTrent](https://github.com/zamp13/SXP/wiki/InfoChooseTrent)) to store messages containing of hashes, salts and number, so then there we can them compared.
We kept all the methods except the setuplistenners method where all algorithm of our protocol is developed. Than step by step we look how it works and then we can see which improvements are possible to do.
1. Recovery of connected users who don't take a part in the exchange but who can therefor be potential TTP. In case of disagreement on this list everyone will add the users not appearing in his list for then to have the more biggest list.
Improvement will bring: Here the problem arises, if is it possible that users stay connected for the exchange or no? Should be found the way to recover connected users with a high average connection time for to be sure which they will stay connected. But even this method could not be infallible and could advantaged the people who know most connected users. We haven't yet found the better method for decide this.

2. The messages exchange: at first it sends the message then wait to have everything received for send the verification message before starting again. Then when it has received all the numbers and before doing the calculation their salts verifies that everything is correspond for to make the calculation allowing to choose the TTP. Then they check that everyone initialized the same TTP. In case of resulting the problem from one attempt, the contract is canceled.

