#### Donnez villes de plus de x habitants qui possèdent plus de  x menages assujettis à l'ISF en 2010 

```
SELECT DISTINCT ?ville
WHERE { ?impot vocab:impot_codeinsee ?codecom;
               rdf:type vocab:impot ;
               vocab:impot_nbrredevables ?nbr;
               vocab:impot_annee '2010'.
        FILTER (?nbr  150).
      ?commune igeo:codeCommune ?codecom ;
               igeo:nom ?ville ;
               idemo:population ?pop ;
               idemo:populationTotale ?popT .
  FILTER (?popT  40000).
}
```

####  Quelle ville possède le plus haut impôt moyen pour ses habitants assujettis à l'ISF ?  

```
SELECT DISTINCT ?ville
WHERE { ?impot vocab:impot_codeinsee ?codecom;
               rdf:type vocab:impot ;
               vocab:impot_impotmoyen ?impM .
      ?commune igeo:codeCommune ?codecom ;
               igeo:nom ?ville .
} ORDER BY DESC(?impM) LIMIT 1 
```
ou
```
SELECT DISTINCT ?ville max(?impM as ?impMax )
WHERE { ?impot vocab:impot_codeinsee ?codecom;
               rdf:type vocab:impot ;
               vocab:impot_impotmoyen ?impM .
      ?commune igeo:codeCommune ?codecom ;
               igeo:nom ?ville .
}
```

####  Donnez Départements qui ont des  villes de plus de x habitants qui possèdent plus de  x menages assujettis à l'ISF en 2010

```
SELECT DISTINCT ?dep
WHERE { ?impot vocab:impot_codeinsee ?codecom;
               rdf:type vocab:impot ;
               vocab:impot_nbrredevables ?nbr;
               vocab:impot_annee '2010'.
        FILTER (?nbr  150).
      ?commune igeo:codeCommune ?codecom ;
               igeo:nom ?ville ;
               idemo:population ?pop ;
               idemo:populationTotale ?popT .
  FILTER (?popT  40000).
      ?dep rdf:type igeo:Departement ;
           igeo:subdivisionDirecte ?arr .
      ?arr igeo:subdivisionDirecte ?commune .
}
```

#### nombre de services de transports accessibles aux handicapés 

```
SELECT DISTINCT count(?desc) AS service
WHERE { ?desc passim:isAccessibilityForDisabledPerson 'Oui' ;
	?desc passim:department ?dep ;	
} group by ?dep .
```

####  impot_moyen total dans le département de l'Hérault par année

```
SELECT DISTINCT sum(?impotM) AS  impotMoyen
WHERE {
	?impot vocab:impot_codeinsee ?codecom;
               rdf:type vocab:impot ;
		vocab:impot_annee ?annee ;
               vocab:impot_impotmoyen ?impotM .
	?commune igeo:codeCommune ?codecom .
        ?dep rdf:type igeo:Departement ;
             igeo:subdivisionDirecte ?arr ;
	     igeo:nom "Hérault" .
        ?arr igeo:subdivisionDirecte ?commune .
     } group by  ?annee;
```

####  nombre de redevables total par département de plus de 500 000 habitants

```
SELECT DISTINCT sum(?nbrR) AS nbreTotal
	WHERE {
	?impot vocab:impot_codeinsee ?codecom;
               rdf:type vocab:impot ;
		vocab:impot_annee ?annee ;
               vocab:impot_nbredevables ?nbrR .
	?commune igeo:codeCommune ?codecom .
        ?dep rdf:type igeo:Departement ;
             igeo:subdivisionDirecte ?arr ;
               idemo:population ?pop ;
               idemo:populationTotale ?popT .
        FILTER (?dep  500000).
        ?arr igeo:subdivisionDirecte ?commune .
     } group by  ?dep;
```

#### coordonnées des "communes"  où il y a un mode de transport train

```
SELECT DISTINCT ?lat ?long
	WHERE {
	?desc passim:modeOfTransport passim:Train ;
                 passim:centerTown ?commune .
        ?commune wgs84_pos:lat ?lat ;
	?commune wgs84_pos:long ?long .
     } 
```
pas sûre 

#### classement de la population des régions où il y a un service de calcul d'itinéraires et horaires

```
SELECT DISTINCT ?nom ?popTotale
	WHERE {
	?desc passim:typeOfService passim:CalculDitineraire ;
              passim:typeOfService passim:Horaires ;
	      passim:region ?region .
        ?region rdf:type igeo:Region ;
		igeo:nom ?nom ;
 		idemo:population ?popLeg ;
	        idemo:populationTotale ?popTotale .
     } ORDER BY DESC ;
```
pas sûre 

