
## Verwendung
### per Comandline
    docker run -p 21:21 -p 80:80 -p 6000-6005:6000-6005 -p 15580-15590:15580-15590/udp -p 25580-25590:25580-25590 -p 35580-35590:35580-35590 -v /home/docker/multicraft:/multicraft -e MC_DAEMON_PW=changeMe -itd --name multicraft mariowi/multicraft
Dieses Beispiel startet einen Dockercontainer mit dem Namen multicraft und den angegebenen Variablen


### per Docker-Compose
Für die nutzer mit Docker-Compose wurde eine Beispiel docker-compose.yml un dem Ordner examples bereitgestellt.

Diese kann nach clonen dieses Repositorys direkt gestartet werden über:

    docker-compose -f examples/docker-compose.yml -d

Es sollten vorher noch die Variablen und Passwörter überprüft nud ggf. angepasst werden.

Mögliche ENV-Variablen sind unter [Variablen]() beschrieben.

### als Container in unRaid
#### Schritt 1: Template Reposirory hinzufügen
In unRaid unter Docker das folgende Template Repository hinzufügen
    https://github/mariowi/multicraft-docker
***#ToDo: ScreenShot hinzufügen***


#### Schritt 2: Container hinzufügen
1. Auf **Add Container** klicken
2. Die default Werte überprüfen und ggf. anpassen, anschließend auf **Apply** klicken.
***#ToDo: ScreenShot hinzufügen***


#### Schritt 4: Warten, bis Image heruntergeladen
Das Image wird nun heruntergeladen un der Container erstellt.
Wenn das erfolgt ist, auf **Done** klicken.
***#ToDo: ScreenShot hinzufügen***


#### Fertig: Multicraft Panel einrichten
Der Container ist nun fertig heruntergeladen nud bereit für die Konfiguration von Multicraft über das Web-Panel.

Das Web-Panel ist zu erreichen über `http://IP_ADRESS:8080`(Port muss ggf. angepasst werden, falls dieser in der Konfiguration angepasst wurde), oder über die Auswahl von **WebUI** bei dem Container in unRaid.
***#ToDo: ScreenShot hinzufügen***

