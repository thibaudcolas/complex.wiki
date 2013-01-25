# old-Specifications #

[TitanPad](http://titanpad.com/neuneu)

## Spécifications fonctionnelles ##
+ Envoyer des requêtes SPARQL
  + prédéfinies (requête sujet)
  + personnalisées
+ Visualiser le résultat sous forme de tableau / graphe
+ Afficher des statistiques d'exécution
  + temps de réponse de la requête, sur chaque SGD / TOTAL
  + mémoire, sur chaque SGD / TOTAL
  + complexité (?)
  + scénario d'exécution :)
+ Afficher les données disponibles et les systèmes de gestion de données disponibles
+ Pouvoir apparier des systèmes de données et des jeux de données
+ Afficher un historique rejouable des précédents tests

## Systèmes de stockage ##
+ TDB 
+ SDB PostgreSQL
+ D2RQ PostgreSQL
+ Neo4J (Sail ?)
+ Sesame (SPARQL Endpoint)
+ SPARQL Endpoint

## Jeux de données ##
+ GeoNames (?)
+ INSEE (RDF)
+ ISF (CSV / SQL contenant les codes communes INSEE)
+ PASSIM (RDF interconnecté aux régions / départements / communes)
+ TAWeb

# Technique

+ J2EE 5
+ Tomcat

# Tâches

## NoSQL
+ NoSQL + Neo4J / HBase + Jena Model -> ThibauT ThibauD
+ Créer un NoSQLModel -> ThibauT
+ Comment Benchmarker une appli java/rdf (https://www.dropbox.com/s/idx04dz9i2lreu6/rapport.pdf ) -> Nam
+ Se renseigner sur les perfs sparql -> Nam

## Application
  + Squelette de l'application -> ThibauT
  + Librairies de graphe / représentation des données -> ThibauD
  + Interface — ThibauD
  + 
+ Trouver un nom (et un logo) — Tous
+ Rapport — Tous

##  Sources de données
 + Geonames (filtrage / formatage) 
 + ISF (ajout années précédentes) Mathilde
