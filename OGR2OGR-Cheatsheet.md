Her er et cheatsheet hvor vi kan dele de OGR2OGR kommandoer, som gør vores liv lettere.

## Kortforsyningens FTP => PostGIS: 
Henter matrikler fra kortforsyningens FTP og smider det i PostGIS <br>
`ogr2ogr -skipfailures -f PostgreSQL PG:"dbname='jeres_db' host='jeres_host' port='5432' user='jeres_bruger' password='jeres_pw'" /vsizip//vsicurl/ftp://'kortforsyning_user':'kortforsyning_pw'@ftp.kortforsyningen.dk/matrikeldata/matrikelkort/SHAPE/1084_SHAPE_UTM32-EUREF89.zip/1084_SHAPE_UTM32-EUREF89/MINIMAKS/BASIS/JORDSTYKKE.shp  -nln "'_00_grundkort._00_02_jordstykke'" -where "KOMKODE='151'" -lco FID='gid' -lco GEOMETRY_NAME='the_geom' -nlt MULTIPOLYGON -t_srs "EPSG:25832"`
 
Oplysninger i single quotes (') skal erstattes med jeres oplysninger og single quotes skal fjernes.