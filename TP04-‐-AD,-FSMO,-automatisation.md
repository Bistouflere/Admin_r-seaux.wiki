# Partie 1 : FSMO
## Objectif
Nous allons approfondir les notions de rôles FSMO (Flexible Single Master Operation) qui sont des rôles spéciaux attribués à des contrôleurs de domaine (DC) spécifiques pour gérer certaines opérations critiques de l'annuaire Active Directory. Il existe 5 rôle que nous avons décris dans le TP précédent. Pour mieux comprendre tout ça nous allons effectuer des manips pour chaque rôles :

- Schema Master
- Domain Naming Master
- RID Master
- PDC Emulator
- Infrastructure Master

Pour réaliser nos tests, nous allons légèrement modifier notre infrastructure. Au départ, nous ne disposions que d’un seul contrôleur de domaine (DC) qui détenait l’ensemble des rôles. Dans le cadre de ce TP, nous allons promouvoir notre machine cliente en tant que second DC. Ensuite, pour chaque rôle que nous souhaitons tester, nous transférerons ce rôle vers le nouveau DC. Ainsi, le premier DC conservera tous les rôles, à l’exception de celui en cours de test, qui sera temporairement attribué au second DC. Pour commencer on va configurer le client pour qu'il soit notre 2eme DC :

- Changer son nom pour DC2

<details>
<summary>Images</summary>

<img width="915" height="691" alt="image" src="https://github.com/user-attachments/assets/59134d21-73df-4dd4-b6af-161ec9b2d3c0" />

Puis redémarrer le serveur.

</details>

- Configurer l'heure

<details>
<summary>Images</summary>

<img width="912" height="690" alt="image" src="https://github.com/user-attachments/assets/743e2482-f833-4f97-86be-0a00bba5ca1e" />

</details>


- Lui mettre une IP statique (au lieu de DHCP)

<details>
<summary>Images</summary>

<img width="916" height="688" alt="image" src="https://github.com/user-attachments/assets/2261bc0b-0e9c-45f5-8c84-b0a16b013f8d" />
<img width="909" height="685" alt="image" src="https://github.com/user-attachments/assets/3defaf05-6681-43b7-abb6-c5c1c1134827" />

</details>


- Lui ajouter le rôle d'AD

<details>
<summary>Images</summary>

<img width="915" height="689" alt="image" src="https://github.com/user-attachments/assets/5ff8ac7d-73e8-42db-b60b-d68a9f7f4894" />

</details>


- Le promouvoir en DC

<details>
<summary>Etapes</summary>

- Cliquer sur promote 

<img width="913" height="692" alt="image" src="https://github.com/user-attachments/assets/520eac66-7621-4cac-992e-7804eac2d75e" />

- On choisi "Add a DC to a existing domain" car nous avons déjà créé notre forêt avec comme domaine stu42.lab et nous voulons avoir 2 DC dans ce même domaine.

<img width="915" height="694" alt="image" src="https://github.com/user-attachments/assets/1204f204-6c36-4cdf-aec2-cef00e28eb05" />

- On a un message d'erreur 

<img width="679" height="504" alt="image" src="https://github.com/user-attachments/assets/93028cb8-1a36-45af-aaad-1f76c241f03e" />

- Il faut donc choisi explicitement le compte admin.

<img width="915" height="685" alt="image" src="https://github.com/user-attachments/assets/c83aa065-2505-4970-86c2-50f05cc26be6" />

- Le reste on laisse tout par défaut et on peut installer.

Note : si problème, consulter la doc du TP03.

<img width="914" height="687" alt="image" src="https://github.com/user-attachments/assets/f6edfdca-03ce-435b-a477-24e4613d90f6" />

</details>

- Maintenant on peut voir grâce à ``netdom query fsmo` que le DC1 détiens les 5 rôles.

<details>
<summary>Images</summary>

<img width="912" height="688" alt="image" src="https://github.com/user-attachments/assets/edc098e8-cd7b-4992-8e27-822555e347c2" />

</details>

Et voilà nous somme maintenant prêt pour tester les 5 rôles.


## Schema Master
### Transférer le rôle de Schema master du DC1 au DC2
- Tout d'abord il faut installer le "snap-in" pour avoir accès à la bonne console grâce à la commande `regsvr32 schmmgmt.dll`.

<details>
<summary>Images</summary>

<img width="912" height="689" alt="image" src="https://github.com/user-attachments/assets/4a212f27-de5c-4411-b1dd-2527440bdda2" />

</details>






## Domain Naming Master
## RID Master
## PDC Emulator
## Infrastructure Master