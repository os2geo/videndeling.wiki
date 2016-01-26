Her er et cheatsheet hvor vi kan dele de OGR2OGR kommandoer, som gør vores liv lettere.

## Kortforsyningens FTP => PostGIS: 
Henter matrikler fra kortforsyningens FTP og smider det i PostGIS. Hvis der er vrøvl med tegnsætningen så prøv kommandoen: <br> `SET PGCLIENTENCODING=LATIN1`<br><br>
`ogr2ogr -skipfailures -f PostgreSQL PG:"dbname='jeres_db' host='jeres_host' port='5432' user='jeres_bruger' password='jeres_pw'" /vsizip//vsicurl/ftp://'kortforsyning_user':'kortforsyning_pw'@ftp.kortforsyningen.dk/matrikeldata/matrikelkort/SHAPE/1084_SHAPE_UTM32-EUREF89.zip/1084_SHAPE_UTM32-EUREF89/MINIMAKS/BASIS/JORDSTYKKE.shp  -nln "'_00_grundkort._00_02_jordstykke'" -where "KOMKODE='151'" -lco FID='gid' -lco GEOMETRY_NAME='the_geom' -nlt MULTIPOLYGON -t_srs "EPSG:25832"`
 
Oplysninger i single quotes (') skal erstattes med jeres oplysninger og single quotes skal fjernes.

##PostGIS => ElasticSearch
`ogr2ogr -progress --config ES_OVERWRITE 1 --config ES_BULK 10000 --config ES_META mapping.json -f "ElasticSearch" http://localhost:9200 PG:"host=my_host port=5432 user=postgres dbname=my_db password=password" "my_postgistable" -nln myindex -t_srs "EPSG:4326"`<br>

`-progress` Viser status på hvor meget data, som er overført mens konverteringer i gang.<br>
`--config ES_BULK 10000` Gør konverteringen af større datasæt hurtigere.<br>
`--config ES_META mapping.json` Her angives en fil hvor mapping opsættes i json format. [Se eksempel](https://github.com/regiongis/regionaldata/blob/master/es_mapping/cvr_mapping.json)<br>
`--config ES_OVERWRITE 1` Overskriver indeks, hvis det allerede eksisterer i ES.<br>
`-nln` Navngiv indekset i ES.<br>
`-t_srs` Transformer koordinatsystemet for geometrierne. Kibana bruger EPSG: 4326.<br> 
<br>
Vær opmærksom på at datokolonner i PostgreSQL skal have det korrekte format, for at indekseringen i ElasticSearch sker uden fejl. Hvis dato castes som timestamp `date::timestamp` i PostgreSQL-viewet, opfylder det formateringen, som ES kræver. 