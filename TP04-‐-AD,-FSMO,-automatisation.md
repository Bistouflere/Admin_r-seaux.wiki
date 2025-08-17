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


- Le promouvoir en DC

<details>
<summary>Images</summary>


</details>


## Schema Master
## Domain Naming Master
## RID Master
## PDC Emulator
## Infrastructure Master