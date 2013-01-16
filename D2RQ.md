# D2RQ : accès aux bases relationnelles avec SPARQL #

[D2RQ](http://d2rq.org/) est un système permettant d'accéder aux données d'une base relationnelle (MySQL, PostgreSQL, Oracle, etc) sous forme de triplets RDF avec SPARQL.

Dans notre cas, nous utilisons une base de données PostgreSQL hébergée sur [Heroku Postgres](https://postgres.heroku.com/). Cette base héberge les données de l'[ISF](http://www.impots.gouv.fr/portal/dgi/public/particuliers.impot?espId=1&pageId=part_isf&impot=ISF&sfid=50), qui y ont été importées après avoir été converties depuis du CSV. Plus spécifiquement, cette base contient le nombre de foyers imposables et le montant des impositions pour l'ISF des communes françaises habitées par plus de 50 foyers imposables, ce sur les années 2008, 2009 et 2010. [Source des données](http://www.nosdonnees.fr/package/isf2009).

Au total, on héberge ainsi 1'200 lignes, soit 6Mo.

## Installation ##

### Création de la base de données sur Heroku Postgres ###

Heroku Postgres propose une version d'essai de sa base de données, gratuite mais très limitée en terme d'espace et de connexions simultanées. Cette base est en revanche très facile à mettre en place et à exploiter. Elle peut ensuite être gérée avec des outils comme [pgAdmin](http://www.pgadmin.org/) ou [Tuples](http://www.tuplesapp.com/).

### Création d'un fichier de mapping D2RQ ###

Pour fonctionner, D2RQ doit créer un [fichier de mapping](http://d2rq.org/d2rq-language) : une spécification de correspondance entre des propriétés RDF et des tables / colonnes de la base relationnelle. La génération de ce fichier est la première étape de toute mise en place de D2RQ.

Pour générer ce fichier, on passe par le script `generate-mapping` fourni avec D2RQ. Ce script, appelé avec les bons paramètres, va accéder à notre base de données et automatiquement créer son mapping.

```bash

./generate-mapping -u username -p ****** -d jdbc-driver-classpath -o outputfilename --verbose jdbcurl

```

Dans le cas de Heroku Postgres, on a :

```bash

./generate-mapping -u tzkzhvxvstissp -p ****** -d org.postgresql.Driver -o mapping-isf.ttl --verbose jdbc:postgresql://ec2-54-243-230-119.compute-1.amazonaws.com:5432/deutubhtp9hpn1?ssl=true&sslfactory=org.postgresql.ssl.NonValidatingFactory;

```

Notons un problème avec les paramètres de l'URI pour Heroku Postgres, qui sont nécessaires pour le bon fonctionnement de JDBC mais qui ne sont pas compris par D2RQ, qui nécessite d'être modifié et recompilé pour fonctionner correctement.

Voici le genre de fichier obtenu :

```turtle

@prefix map: <file://mapping-isf.ttl#> .
@prefix db: <> .
@prefix vocab: <vocab/> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix d2rq: <http://www.wiwiss.fu-berlin.de/suhl/bizer/D2RQ/0.1#> .
@prefix jdbc: <http://d2rq.org/terms/jdbc/> .

map:database a d2rq:Database;
	d2rq:jdbcDriver "org.postgresql.Driver";
	d2rq:jdbcDSN "jdbc:postgresql://ec2-54-243-230-119.compute-1.amazonaws.com:5432/deutubhtp9hpn1?ssl=true&sslfactory=org.postgresql.ssl.NonValidatingFactory";
	d2rq:username "tzkzhvxvstissp";
	d2rq:password "";
	.

# Table impot
map:impot a d2rq:ClassMap;
	d2rq:dataStorage map:database;
	d2rq:uriPattern "impot/@@impot.codeinsee|urlify@@/@@impot.annee@@";
	d2rq:class vocab:impot;
	d2rq:classDefinitionLabel "impot";
	.
map:impot__label a d2rq:PropertyBridge;
	d2rq:belongsToClassMap map:impot;
	d2rq:property rdfs:label;
	d2rq:pattern "impot #@@impot.codeinsee@@/@@impot.annee@@";
	.
map:impot_codeinsee a d2rq:PropertyBridge;
	d2rq:belongsToClassMap map:impot;
	d2rq:property vocab:impot_codeinsee;
	d2rq:propertyDefinitionLabel "impot codeinsee";
	d2rq:column "impot.codeinsee";
	.
map:impot_nbredevables a d2rq:PropertyBridge;
	d2rq:belongsToClassMap map:impot;
	d2rq:property vocab:impot_nbredevables;
	d2rq:propertyDefinitionLabel "impot nbredevables";
	d2rq:column "impot.nbredevables";
	d2rq:datatype xsd:integer;
	.
map:impot_patrimoinemoyen a d2rq:PropertyBridge;
	d2rq:belongsToClassMap map:impot;
	d2rq:property vocab:impot_patrimoinemoyen;
	d2rq:propertyDefinitionLabel "impot patrimoinemoyen";
	d2rq:column "impot.patrimoinemoyen";
	d2rq:datatype xsd:integer;
	.
map:impot_impotmoyen a d2rq:PropertyBridge;
	d2rq:belongsToClassMap map:impot;
	d2rq:property vocab:impot_impotmoyen;
	d2rq:propertyDefinitionLabel "impot impotmoyen";
	d2rq:column "impot.impotmoyen";
	d2rq:datatype xsd:integer;
	.
map:impot_annee a d2rq:PropertyBridge;
	d2rq:belongsToClassMap map:impot;
	d2rq:property vocab:impot_annee;
	d2rq:propertyDefinitionLabel "impot annee";
	d2rq:column "impot.annee";
	d2rq:datatype xsd:integer;
	.

```

## Utilisation ##

### Ligne de commande ###

Via le terminal, D2RQ est capable de produire des dumps RDF (commande `dump-rdf') ou de lancer des requêtes SPARQL (commande `d2r-query`).

### Serveur ###

D2RQ peut être utilisé via un serveur qui va permettre d'explorer les données, en utilisant la commande `d2r-server`.

### Java ###

### Gestion des dépendances ### 

Avant tout usage, il est important de satisfaire les dépendances de D2RQ pour pouvoir l'utiliser dans un projet le combinant avec [TDB](https://jena.apache.org/documentation/tdb/index.html) et [SDB](https://jena.apache.org/documentation/sdb/index.html). Il faut donc utiliser une même version de Jena partout, ors la dernière version de D2RQ nécessitait Jena 2.7.0 alors que les autres outils étaient plus à jour (2.7.3 ou 2.7.4). Il a donc fallu recompiler D2RQ depuis [ses sources](https://github.com/d2rq/d2rq) avec les nouvelles dépendances.

On a utilisé les modifications effectuées par le développeur principal de D2RQ ([https://github.com/d2rq/d2rq/commit/19976adf4793970784b9d8564a5bcc0886a075db](https://github.com/d2rq/d2rq/commit/19976adf4793970784b9d8564a5bcc0886a075db)) pour utiliser la dernière version stable de l'outil (0.8.1) avec Jena 2.7.3. Il a aussi fallu faire d'autres changements moins évidents.

### Utilisation avec Jena ###

D2RQ peut ensuite être utilisé avec l'API de Jena au travers d'un `ModelD2RQ` :

```java
import com.hp.hpl.jena.query.*;
import com.hp.hpl.jena.rdf.model.Model;
import de.fuberlin.wiwiss.d2rq.jena.ModelD2RQ;


public class TestD2 {
	public static void main(String[] args) {
		// Set up the ModelD2RQ using a mapping file.
		Model m = new ModelD2RQ("file:mapping-isf.ttl");

	    Query query = QueryFactory.create("SELECT * WHERE {?s ?p ?o} LIMIT 10");
	    QueryExecution qexec = QueryExecutionFactory.create(query, m) ;

	    try {        
	        ResultSet rs = qexec.execSelect();
	        ResultSetFormatter.out(System.out, rs, query);
		}
	    finally {
	        qexec.close();
	    }
	}
}
```


## Dataclips ##

### SELECT * ###

[https://postgres.heroku.com/dataclips/fjnqljayuqicgbqbssnouvqksfpl](https://postgres.heroku.com/dataclips/fjnqljayuqicgbqbssnouvqksfpl)

## Nombre de lignes par année ##

[https://postgres.heroku.com/dataclips/hobmwgvsxysbtxmoficflweafqha](https://postgres.heroku.com/dataclips/hobmwgvsxysbtxmoficflweafqha)

## insertion données ISF dans base de données postgresql (localement) ##
les données des ménages assujettis à l'ISF pour les années 2003 à 2010 sont disponibles au format csv.
le fichier isf.sql créé la table IMPOT  et insère ces données (voir ci-dessous).

_creation table_

```
CREATE TABLE IMPOT (
  CodeINSEE char(10),
  NbRedevables integer,
  PatrimoineMoyen integer,
  ImpotMoyen integer,
  Annee integer,
  PRIMARY KEY (CodeINSEE, Annee)
);
```

_insertion_

```
    COPY IMPOT
    FROM 'chemin_vers_isf_annee.csv'
    WITH  DELIMITER  AS  E'\t';
```