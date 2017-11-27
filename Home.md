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

Pour l’implémentation nous avons tout d'abord créer une classe specifiant la structure permettant de stocker les messages contenant les hashs , sels et nombre pour pouvoir ensuite les comparer.
Nous avons garder toutes les méthodes à part la méthode setuplistenners ou tous l'algorithme de notre protocole est developpé. Regardons etapes par etapes comment ca marche pour ensuite voir les améliorations possibles.  
1. Récupération des utilisateurs connectés ne participants pas à l'échange qui pourront donc etre des TTP potentiels. En cas de désaccord sur cette liste tout le monde ajoutera les utilisateurs n'apparaissant pas dans sa liste pour avoir la plus grande liste. 
Amélioration a apporter : Ici le problème se pose de est ce que les utilisateurs possibles resteront connecte pour l’échange ou non ? Il faudrait trouver un moyen de récupérer les utilisateurs connecté et ayant un temps de connexion moyen élevé pour être avoir plus de chance qu'il reste connecté. Mais même cette méthode ne serait pas infaillible et elle pourrait avantagé des personnes connaissant les personnes les plus connectés.Nous n'avons pour l'instant pas encore trouvé la meilleure méthode.

2. Echange des messages, tout d'abord il envoie le message puis attends d'avoir tout recu pour envoye un message de verification avant de recommencer. Puis lorsqu'il a recu tout les nombres et leurs sels verifie que tout correspond avant de faire le calcul pour faire le calcul permettant de choisir le TTP. Puis ils verifient que tout le monde initialise bien le meme ttp. En cas de probleme résultant d'une tentative, le contrat est annulé.
