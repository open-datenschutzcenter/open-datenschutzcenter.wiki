Installationsanleitung und ein Foliensatz mit Screenshots steht auf https://h2-invent.com/software/odc zur Verfügung.

# Download oder Git Clone
Laden Sie sich die Dokumente als .ZIP Archiv auf Ihren lokalen PC oder über SSH mit Git Clone direkt auf den Server herunter.

Entpacken Sie das ZIP Archiv an dem gewünschten Ort und führen Sie die Installation über die Server (SSH) Konsole fort.

In diesem Archiv sind alle SRC und Template Files und alles für die Docker Installation enthalten.

## Datenbank anlegen
Open Datenschutzcenter arbeitet aktuell nur mit einer MySQL oder MariaDB Datenbank.

Legen Sie eine leere SQL Datenbank an.

# Docker Installation
Zum Testen des Open Datenschutzcenters steht eine fertige Docker-Compose Installation zur Verfügung.

## Installation
* Installieren Sie das Open-Datenschutzcenter indem Sie __sudo bash installDockerUbuntu.sh__ bzw. __sudo bash installDockerDebian.sh__ ausführen
* Falls docker und docker-compose bereits manuell installiert wurden, führen sie __sudo bash installOdcDocker.sh__ ausl

# Manuell Installieren
# NGINX und PHP
Auf dem Server muss nginx/apache2 php (7.4) und mariadb installiert sein.
Zusätzlich müssen folgende php erweiterungen aktiviert werden:
  - nginx
  - curl
  - "php{{ php_version }}"
  - "php{{ php_version }}-fpm"
  - "php{{ php_version }}-common"
  - "php{{ php_version }}-cli"
  - "php{{ php_version }}-ldap"
  - "php{{ php_version }}-curl"
  - "php{{ php_version }}-mbstring"
  - "php{{ php_version }}-gd"
  - "php{{ php_version }}-mysqli"
  - "php{{ php_version }}-xml"
  - "php{{ php_version }}-gettext"
  - "php{{ php_version }}-fileinfo"
  - "php{{ php_version }}-ctype"
  - "php{{ php_version }}-zip"
  - "php{{ php_version }}-intl"
  - "php{{ php_version }}-mcrypt"
  - "php{{ php_version }}-mysql"

## .env.local anlegen
Erstellen Sie eine leere .env.local Datei im Root Verzeichnis von ODC und kopieren Sie den Text mit Ihren Anpassungen in das Dokument.

[Zum Beispiel der .env.local aus dem Master Branch](https://github.com/H2-invent/open-datenschutzcenter/blob/master/.env.sample)

Die Daten für den KeyCloak Identity Provider müssen vom KeyCloak Server entnommen werden. Um diese Daten zu erhalten, müssen Sie erst einen KeyCloak Server einrichten, einen REALM erstellen und in diesem REALM eine Client Anwendung registrieren. Als Access Type muss Confidential eingestellt werden. Damit erhalten Sie dann eine Client_ID und ein Client Secret.
```
###> hwi/oauth-bundle ###
OAUTH_KEYCLOAK_CLIENT_ID=addHere
OAUTH_KEYCLOAK_CLIENT_SECRET=addHere
OAUTH_KEYCLOAK_SERVER=addHere/auth
OAUTH_KEYCLOAK_REALM=addHere
###< hwi/oauth-bundle ###
```

### Apache Konfiguration oder NGINX Konfiguration
Für den Apache Server wird noch eine VirtualHost Config benötigt.

Symfony benötigt die Option **FollowSymLinks **und **mod_rewrite** aktivert. Natürlich wird auch eine **SSL Verschlüsselung** empfohlen.

[Apache2 VirtualHost Config](https://github.com/H2-invent/open-datenschutzcenter/wiki/Apache-Config-f%C3%BCr-den-Datenschutzcenter)

(NGINX)
Wie auf dieser Seite beschrieben muss eine NGINX config erstellt werden: https://symfony.com/doc/current/setup/web_server_configuration.html#nginx

## Vendor Dateien mit dem Composer installieren
Im nächsten Schritt müssen Sie alle Vendor Dateien über den composer installieren

Führen Sie dabei den Befehl in der SSH Konsole aus.
````
php composer.phar install
````

## Datenbank initiieren
Erstellen Sie das Datenbank Schema über die SSH Konsole mit einem der folgenden Befehle.

Führen Sie dabei den Befehl in der SSH Konsole aus.
````
php bin/console doc:mig:mig
````

__Verschlüsseln der Datenbank__
````
php bin/console doctrine:encrypt:database
````

__Entschlüsseln der Datenbank__

Die Datenbank kann mit Hilfe des Halite Keys wieder entschlüsselt werden.
````
php bin/console doctrine:decrypt:database
````
Wichtig: Verschlüsseln Sie nur einmal die Datenbank und erstellen Sie gegelmäßig Backups der Datenbank und des Halite.Keys. Ohne diesen können Sie die Datenbank nicht mehr lesen.

## NPM install und NPM run build
Alle statischen JavaScript Dokumente werden nachträglich heruntergeladen und mit WebPack verarbeitet. Für die Erstellung der CSS und JS Daten wird daher NodeJS auf dem Server benötigt. Der erste Durchlauf von npm install kann lange dauern und den Server zu 100% auslasen.
````
npm install
npm run build
````

## Berechtigungen in root Ordner anpassen
Nach dem der Setup muss noch einmal die Berechtigung für den Ordner korrekt gesetzt werden. Je nach Server OS und Webserver müssen unterschiedliche Benutzer eingetragen werden.
````
chown -R www-data:www-data </path/to/odc/>
````

## Im Keycloak anmelden und erstes Team anlegen
Wenn kein Team im ODC angelegt ist, wird automatisch beim ersten mal ein first-run Team Angelegt. Der erste Benutzer erhält automatisch die Admin Berechtigungen für dieses Team.
