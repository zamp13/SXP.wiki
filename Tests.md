# Tests
## HashTest

This class test if the password and salt fills with the hash. There are 3 salts, hash and password which are tested which are tested for all possible combinations.

## ProtocolChooseTrentTest and ProtocolChooseTrentForTest

Dans la class ProtocolChooseTrentTest va simuler un protocole entier en utilisant UserForTest qui simule un utilisateur .
Pour chaque partie de calcule ou de verification de hash avec les nombres et salts, il appel la class ProtocolChooseTrentForTest qui va effecteur tous les asserts correspondant a l'etape ou elle est appelée.