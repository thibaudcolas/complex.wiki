# Organisation du projet et difficultés #

Ayant réuni deux groupes (quatre personnes) pour ce projet, l'organisation de l'équipe n'a pas pu être laissée au hasard et nous avons dû fixer des moyens de communication, de partage des recherches et du développement.

## Organisation du projet ##

Nous nous sommes principalement basés sur l'outil [GitHub](http://github.com), qui offre l'une des meilleures gestions du code possible (via Git), ainsi qu'un outil de documentation performant (ce wiki), et la possibilité de gérer tâches, versions, bugs et participation de manière agréable.

En complément, nous avons utilisé [TitanPad](http://titanpad.com/neuneu), un outil d'édition de documents collaboratif, qui permet de travailler en temps réel à plusieurs sur un document tout en chattant.

Le projet est principalement réalisé avec l'IDE [Eclipse](http://eclipse.org), et les configurations sont suffisamment génériques pour que tous aient pu accéder, éditer et travailler sur l'ensemble du projet.

### Configuration des systèmes de stockage ###

Afin de pouvoir commencer nos tests dans un environnement de travail le plus commun possible, nous avons déployé des bases de données sur des fournisseurs de databases-as-a-service (Heroku Postgres et Xeround).

- [Heroku Postgres et D2RQ](https://github.com/masalthunlass/complex/wiki/D2RQ)
- [SDB et Xeround](https://github.com/masalthunlass/complex/wiki/Jena-SDB)

### Répartition des tâches ###

Venant de formations différentes, nous nous sommes répartis les tâches de manière à ne pas trop effectuer de modifications conflictuelles et à associer au mieux les capacités de chacun aux problèmes présentés par ce projet.

C'est l'usage de [Git](http://git-scm.org) qui rend ce travail simultané possible et surtout facile.

## Difficultés ##

### Gestion des dépendances du projet ###

L'une des premières difficultés dans l'interconnexion de stockages de données était de gérer les librairies dont chaque système dépendait.

Par exemple, dans leurs dernières versions, Jena TDB utilise Jena 27.4, alors que SDB est resté à la version 2.7.3.  
Ici, la solution était simple et il a suffi d'utiliser une version de TDB plus ancienne.

Mais dans le cas de D2RQ, la librairie demandée était Jena 2.7.0 (premier build chez Apache). Ne pouvant avoir deux fois Jena dans le même buildpath, il a donc été nécessaire de recompiler la dernière version de D2RQ (open-source) avec Jena 2.7.3. Une tâche difficile en apparence, mais qui a été facilitée grâce au port de D2RQ à Jena 2.7.4 dans sa dernière version en cours de développement.

D2RQ ayant été réécrit entre temps, il a tout de même été nécessaire de faire des changements importants dans son code, pouvant potentiellement causer des bugs.

Quoiqu'il en soit, les trois librairies fonctionnent maintenant de concert et notre dépôt Git contient une version de D2RQ compilée avec Jena 2.7.3.

### Génération de modèles Jena ###

### Volume de données ###

### bases NoSql ###

Le stockage en bases de données noSQL pose de nombreuses questions : le choix du type de base noSQL ( orienté graphe, orienté clé/valeur, orienté colonne), la manière de structurer les triples pour le stockage dans une telle base, la mise en place d'une interrogation sparql par une liaison avec l'API Jena. Or les solutions existentes, qui permettent de travailler avec Jena, sont peu nombreuses et difficiles à mettre en place.

### Benchmarking ###

L'une des facettes selon nous les plus intéressantes de ce projet est son approche de l'interconnexion de stockages de données via le benchmarking. Cette problématique très légitime apporte un objectif tangible à l'application : être capable de comparer différentes configurations pouvant exister dans une application en production.

Toutefois, le problème du benchmark de requêtes SPARQL et d'accès aux différents stores n'est pas vraiment du même acabit que celui d'interconnexion de stores.

Il ne faut donc pas considérer notre réalisation comme un bon exemple en matière de benchmarks, mais plutôt comme une tentative qu'il reste à continuer pour arriver à des résultats fiables.

---
* [Sommaire](https://github.com/masalthunlass/complex/wiki/Home)
* [<< Chapitre 3 - Réalisation](https://github.com/masalthunlass/complex/wiki/3_Réalisation)
* [>> Chapitre 5 - Conclusion](https://github.com/masalthunlass/complex/wiki/5_Conclusion)
