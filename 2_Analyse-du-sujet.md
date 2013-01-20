 
## [2.1 Jeux de données](https://github.com/masalthunlass/complex/wiki/2.1_Jeux-de-données)
L'objectif du sujet est l'exploitation de diverses sources de données. [(décrites dans la partie 1.3)](https://github.com/masalthunlass/complex/wiki/1.3_Jeux-de-données.md) Nos données sont toutes en lien avec des entités géographiques en France : les ontologies de l'INSEE et de GEONAMES ont une place prépondérante.

## [2.2 API Jena et systèmes de stockage](https://github.com/masalthunlass/complex/wiki/2.2_API-Jena)

Ce projet s'articule autour de  l'API de Jena et de ses modèles.

D'autre part, les données doivent être réparties au sein de systèmes de gestion de données différents. De notre volonté de comparaison des performances des systèmes a découlé le choix de toutes les technologies liée à cette API. Nous avons donc naturellement retenu les systèmes de gestion de données suivants : [(décrits dans la partie 3.2)](https://github.com/masalthunlass/complex/wiki/3.2_Stockage-des-données.md )

(image à rajouter que je dois faire)

* **SDB** : Jena propose un triplestore adossé à une SGBD relationnelle au schéma oblivious uniquement.
S'il est avantageux de pouvoir stocker des triplets sans les inconvénients liés à la rigueur du schéma relationnel, cette méthode suppose une multiplication des auto-jointures qui affecte peut être ses performances.
* **TDB** : Comme tout triplestore natif, TDB est une solution souple sans schéma prédéfini. Ce qui en terme de performances concentre la problématique sur l'accès aux données stockées dans des fichiers physiques.
* **D2RQ** : Le choix de ce système est également motivé par le fait qu'il est plus adapté de stocker des données de fichiers csv dans une relation d'un schéma relationnel.
* **memoryModel** : Enfin,le dernier système que propose cet Api est le stockage d'un graphe rdf en mémoire.

## 2.3 Interrogation en SPARQL 

Nous avons choisi d'exploiter la réprésentation Model spécifique à Jena : elle nous permet de construire un Model composite, union des graphes obtenus à partir de nos sources de données. Les requêtes SPARQL sont effectuées sur le modèle ainsi créé.

---
* [Sommaire](https://github.com/masalthunlass/complex/wiki/Home)
* [<< 1.3 Jeux de données](https://github.com/masalthunlass/complex/wiki/1.3_Jeux-de-données)
* [>> 2.1 Jeux de données](https://github.com/masalthunlass/complex/wiki/2.1_Jeux-de-données)
