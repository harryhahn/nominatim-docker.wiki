Zuerst die Dateien in ein Verzeichnis zb > nominatim8181 kopieren. Quelle ist das Github Repository
Diese Dateien entsprechend anpassen zb den name port ...
> Dockerfile
	
> docker-entrypoint.sh

> local.php
	
> nominatim.conf	


Dann das Image bauen mit !! den PUNKT am ende nicht vergessen

> docker build -t harryhahn/nominatim8181 .

Das folgende  docker-compose file anpassen: (container name port ...)

  `version: '3.3'`  
  `services:`  
    `nominatim8181:`  
        `ports:`  
            `- '8181:8181'`  
        `environment:`  
            `- 'NOMINATIM_PBF_URL=http://download.geofabrik.de/europe/germany-latest.osm.pbf'`  
        `container_name: nominatim8181`  
        `image: harryhahn/nominatim8181:latest`  
        
> docker-compose up  

ausführen