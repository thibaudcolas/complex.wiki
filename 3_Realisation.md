
L'architecture de l'application peut être représentée sous la forme suivante :

![archi applicative](https://raw.github.com/wiki/masalthunlass/complex/img/app/archi.png)

Nous avons fait le choix de développer une application J2EE. Elle fournit un client léger (client web HTML + JS) lors de l'accès à la racine (route /).

Dans le but d'optimiser la généricité et l'extensibilité de notre application, nous avons mis en place un système de configuration via des fichiers. Le chemin vers le répertoire dans lequel se situe ces fichiers est définit dans le fichier web.xml de l'application web. Dans ce répertoie figure quatre types de fichiers de configuration :

* sources.properties : déclare les appariements possibles, c'est à dire les systèmes de données dans lesquels les jeux de données sont disponibles (par exemple ici le seul jeu de données disponible dans d2rq est isf).
```
geonames.availablein = tdb,sdb,memory
inseepop.availablein = tdb,sdb,memory
inseecog.availablein = tdb,sdb,memory
monuments.availablein = tdb,sdb,memory
isf.availablein = d2rq,tdb,sdb,memory
passim.availablein = tdb,sdb,memory
```
* sdb-[dataname].ttl : configurations SDB du jeu de données "dataname", au format turtle,
* d2rq-[dataname].ttl : configuration D2RQ du jeu de données "dataname", au format turtle,
* [dataname].properties : fichier properties du jeu de données "dataname", déclarant les chemin vers les fichiers de configuration sdb et d2rq.

## [3.1 Modèles Jena](https://github.com/masalthunlass/complex/wiki/3.1_Modeles-Jena)
## [3.2 Stockage des données](https://github.com/masalthunlass/complex/wiki/3.2_Stockage-des-donnees)
## [3.3 Soumission d'une requête](https://github.com/masalthunlass/complex/wiki/3.3_Soumission -d'une-requete)
## [3.4 Interface utilisateur](https://github.com/masalthunlass/complex/wiki/3.4_Interface-utilisateur)

---
* [Sommaire](https://github.com/masalthunlass/complex/wiki/Home)
* [<< 2.3 Interrogation SPARQL](https://github.com/masalthunlass/complex/wiki/2.3_Interrogation-SPARQL)
* [>> 3.1 Modèles Jena](https://github.com/masalthunlass/complex/wiki/3.1_Modeles-Jena)
