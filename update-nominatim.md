In der Docker Instanz    

[Noominatim Update beschreibung](https://nominatim.org/release-docs/latest/admin/Import-and-Update/)  
 
`apt-get update`  
//nano installieren  
`apt-get install nano`  
als root: adduser user group  
`adduser harryhahn root`  
`adduser nominatim root`    
// dito für den Postgres SQL Server  
`sudo -u postgre create user -s harryhahn`  
`sudo -u postgre create user -s root`  
// python installieren  
`apt-get install python3`  
`apt-get install python3-pip`  
`pip3 install -user osmium`  
in srv/nominatiom/build/settings/local.php folgendes einfügen  
@define('CONST_Pyosmium_Binary', '/home/harryhahn/.local/bin/pyosmium-get-changes');  
user wurde mit harryhahn ersetzt.  
nun müsste es ohne Fehler gehen. Bitte Reihenfolge beachten.  
sudo php ./utils/update.php --init-updates  
sudo php ./utils/update.php --import-osmosis-all 


  






