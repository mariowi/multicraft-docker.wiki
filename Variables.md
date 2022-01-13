
## Verwendbare Environment-Variablen sind:
Die folgenden Environment-Varialen werden verwendet, um die unterschiedlichen Konfigurations-Dateien an die persönlichen Bedürfnisse anzupassen.
- `MC_DAEMON_ID` (`1`) ID unter welcher der Deamon installiert wird. Es können mit einem Panel (einer Web-Oberfläche) mehrere Deamon verwaltet werden. Diese werden mithilfe dieser ID unterschieden. 
- `MC_DAEMON_PW` (`ChangeMe`) Passwort zur Authentifizierung am Daemon, wird ebenfalls für die Installation/Einrichtung der Web-Oberfläche benötigt
- `MC_KEY` (`no`) Lizenz-Key, wenn vorhanden.
- `MC_DB_ENGINE` (`sqlite`) Datenbank-Engine, hier kann zwischen `sqlite` und `mysql` gewählt werden. Die sqlite Datenbank, als default, ist eine interne Datenbank in dem Container selbst. Als externe Datenbank `mysql` kann eine MySQL oder Maria-DB verwendet werden, hierbei müssen noch der DB-Host, DB-User und dessen Passwort angegeben werden
- `MC_DB_HOST` (`db`) Datenbank Hostname oder IP-Adresse (muss nur angegeben werden, wenn `MC_DB_ENGINE`=`mysql`)
- `MC_DB_USER` (`mc_user`) Datenbanknutzer für Multicraft mit Zugriff auf die beiden Datenbanken. (muss nur angegeben werden, wenn `MC_DB_ENGINE`=`mysql`)
- `MC_DB_PASSWORD` (`ChangeMe`) Passwort zur Verbindung zum Deamon. Wird bei der Einrichtung des Panel benötigt und dort eingetragen. (muss nur angegeben werden, wenn `MC_DB_ENGINE`=`mysql`)
- `MC_DB_CHARSET` (`utf8`) Charset der Datenbank. (optional; muss nur angegeben werden, wenn `MC_DB_ENGINE`=`mysql`)
- `MC_DB_NAME` (`multicraft_daemon`) Datenbank-Name für die Deamon Datenbank. Diese kann hier angepasst werden, ansonsten wird als Standar multicraft_daemon verwendet. (muss nur angegeben werden, wenn `MC_DB_ENGINE`=`mysql`)
- `MC_DB_NAME_WEB` (`multicraft_panel`) Datenbankname für die Web-Oberfläche, das Panel, kann wie die Daemon-Datenbank hier angepasste werden. (muss nur angegeben werden, wenn `MC_DB_ENGINE`=`mysql`)
- `MC_SERVER_ADMIN` (`webmaster@localhost`) Email Adresse des Server-Admins.
- `MC_SERVER_NAME` (kein default) hier kann der Servername angegeben werden, unter welchem der Multicraft Server errecihbar ist, wie zum Beispiel `multicraft.example.com`. Dieser wird in der Apache-Config eingetragen.
- `MC_FTP_SERVER` (`y`) Aktivierung des internen FTP-Servers
- `MC_FTP_IP` (`0.0.0.0`) 
- `MC_FTP_PORT` (`21`)
- `MC_MULTIUSER` (`n`) Aktivierung des Multiuser-Betriebs von Multicraft (`n`,`y`) Ist zur Zeit nicht implementiert, Variable wird daher noch nicht beachtet.
