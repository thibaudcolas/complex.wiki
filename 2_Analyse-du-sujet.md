 
## [2.1 Jeux de données](https://github.com/masalthunlass/complex/wiki/2.1_Jeux-de-données)
L'objectif du sujet est l'exploitation de diverses sources de données. 

## [2.2 API Jena](https://github.com/masalthunlass/complex/wiki/2.2_API-Jena)

Ce projet s'articule autour de  l'API de Jena et de ses modèles. De notre volonté de comparaison des performances des systèmes a découlé le choix de technologie liée à cette API. Nous avons retenu les systèmes de gestion de données suivants : [(décrits dans la partie 3.2)](https://github.com/masalthunlass/complex/wiki/3.2_Stockage-des-données.md )

* **SDB** : Jena ne propose un triplestore adossé à une SGBD relationnelle au schéma oblivious uniquement.
S'il est avantageux de pouvoir stocker des triplets sans les inconvénients liés à la rigueur du schéma relationnel, cette méthode suppose une multiplication des auto-jointures qui affecte peut être ses performances.
* **TDB** : ce système
* **D2RQ** : le choix de ce système est également motivé par le fait qu'il est plus adapté de stocker des données de fichiers csv dans une relation d'un schéma relationnel.
* **memoryModel** : 



## [2.3 Système de stockage](https://github.com/masalthunlass/complex/wiki/2.3_Systèmes-de-stockage)

Les données doivent être réparties au sein de systèmes de gestion de données différents.

---
* [Sommaire](https://github.com/masalthunlass/complex/wiki/Home)
* [<< 1.3 Jeux de données](https://github.com/masalthunlass/complex/wiki/1.3_Jeux-de-données)
* [>> 2.1 Jeux de données](https://github.com/masalthunlass/complex/wiki/2.1_Jeux-de-données)
