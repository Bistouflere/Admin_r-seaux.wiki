# Partie 1 : FSMO
## Objectif
Nous allons approfondir les notions de rôles rôles FSMO (Flexible Single Master Operation) qui sont des rôles spéciaux attribués à des contrôleurs de domaine (DC) spécifiques pour gérer certaines opérations critiques de l'annuaire Active Directory. Il existe 5 rôle que nous avons décris dans le TP précédent. Pour mieux comprendre tout ça nous allons effectuer des manips pour chaque rôles :

- Schema Master
- Domain Naming Master
- RID Master
- PDC Emulator
- Infrastructure Master

Pour réaliser nos test on va modifier un peu notre infra : de base nous n'avions qu'un DC qui possède tous les rôles. Pour ce TP nous allons promouvoir notre client en DC, puis pour chaque rôle que nous allons tester nous transfèrerons ce rôle vers le nouveau DC. Donc notre premier DC aura tous les rôle sauf celui qui nous voulons tester qui lui sera sur le nouveau DC


## Schema Master
## Domain Naming Master
## RID Master
## PDC Emulator
## Infrastructure Master