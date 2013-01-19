Commande pour le prétraitement du fichier rdf geonames: 

cat complex/resources/data/geonames_insee_reg_dept.rdf | grep '<Feature rdf:about=' | curl -L -H "Accept: application/rdf+xml" $(sed 's@^.*\="\(.*\)">$@\1@'){about}.rdf | grep -v '?xml' | grep -v 'rdf:RDF' >> final.rdf
