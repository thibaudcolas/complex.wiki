#### Donnez villes de plus de x habitants qui possèdent plus de  x menages assujettis à l'ISF en 2010 #### 

```
SELECT DISTINCT ?ville
WHERE { ?impot <vocab:impot_codeinsee> ?codecom;
               <rdf:type> <vocab:impot> ;
               <vocab:impot_nbrredevables> ?nbr;
               <vocab:impot_annee> '2010'.
        FILTER (?nbr > 150).
      ?commune <igeo:codeCommune> ?codecom ;
               <igeo:nom> ?ville ;
               <idemo:population> ?pop ;
               <idemo:populationTotale> ?popT .
  FILTER (?popT > 40000).
}
```

####  Quelle ville possède le plus haut impôt moyen pour ses habitants assujettis à l'ISF ?  #### 

```
SELECT DISTINCT ?ville
WHERE { ?impot <vocab:impot_codeinsee> ?codecom;
               <rdf:type> <vocab:impot> ;
               <vocab:impot_impotmoyen> ?impM .
      ?commune <igeo:codeCommune> ?codecom ;
               <igeo:nom> ?ville .
} ORDER BY DESC(?impM) LIMIT 1 
```
ou
```
SELECT DISTINCT ?ville max(?impM as ?impMax )
WHERE { ?impot <vocab:impot_codeinsee> ?codecom;
               <rdf:type> <vocab:impot> ;
               <vocab:impot_impotmoyen> ?impM .
      ?commune <igeo:codeCommune> ?codecom ;
               <igeo:nom> ?ville .
}
```

####  Donnez Départements qui ont des  villes de plus de x habitants qui possèdent plus de  x menages assujettis à l'ISF en 2010 #### 

```
SELECT DISTINCT ?dep
WHERE { ?impot <vocab:impot_codeinsee> ?codecom;
               <rdf:type> <vocab:impot> ;
               <vocab:impot_nbrredevables> ?nbr;
               <vocab:impot_annee> '2010'.
        FILTER (?nbr > 150).
      ?commune <igeo:codeCommune> ?codecom ;
               <igeo:nom> ?ville ;
               <idemo:population> ?pop ;
               <idemo:populationTotale> ?popT .
  FILTER (?popT > 40000).
      ?dep <rdf:type> <igeo:Departement> ;
           <igeo:subdivisionDirecte> ?arr .
      ?arr <igeo:subdivisionDirecte> ?commune .
}
```

