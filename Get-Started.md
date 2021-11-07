Installationsanleitung und ein Foliensatz mit Screenshots steht auf https://h2-invent.com/software/odc zur Verfügung.

## 1. Download oder Git Clone
Laden Sie sich die Dokumente als .ZIP Archiv auf Ihren lokalen PC oder über SSH mit Git Clone direkt auf den Server herunter.

Entpacken Sie das ZIP Archiv an dem gewünschten Ort und führen Sie die Installation über die Server (SSH) Konsole fort.

In diesem Archiv sind alle SRC und Template Files enthalten. Die Datenbank muss später separat angelegt und eingerichtet werden. Hierfür bieten wir eine vorgefertigte SQL Datei zum Kaufen an.

## 2. Datenbank anlegen
Open Datenschutzcenter arbeitet aktuell nur mit einer MySQL oder MariaDB Datenbank.

Legen Sie eine leere SQL Datenbank an.

## 3. .env.local anlegen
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

### 3.1. Apache Konfiguration
Für den Apache Server wird noch eine VirtualHost Config benötigt.

Symfony benötigt die Option **FollowSymLinks **und **mod_rewrite** aktivert. Natürlich wird auch eine **SSL Verschlüsselung** empfohlen.

[Apache2 VirtualHost Config](https://github.com/H2-invent/open-datenschutzcenter/wiki/Apache-Config-f%C3%BCr-den-Datenschutzcenter)

## NPM Assets installieren
Im nächsten Schritt müssen Sie alle Packages mit Node NPM installiert

Führen Sie dabei den Befehl in der SSH Konsole aus.
````
npm install
````

## 4. Vendor Dateien mit dem Composer installieren
Im nächsten Schritt müssen Sie alle Vendor Dateien über den composer installieren

Führen Sie dabei den Befehl in der SSH Konsole aus.
````
php composer.phar install
````

## 5. Datenbank initiieren
Erstellen Sie das Datenbank Schema über die SSH Konsole mit einem der folgenden Befehle.

Führen Sie dabei den Befehl in der SSH Konsole aus.
````
php bin/console doctrine:schema:create
php bin/console doctrine:schema:update --force
````

## 6. Team anlegen
Der Open-Datenschutzcenter ist Mandaten fähig (Team). das Anlegen von Teams ist aktuell noch nicht über die Anwendung möglich, sondern kann nur direkt in der Datenbank durchgeführt werden. Dafür muss in der Tabelle Team für jedes Team eine neue Zeile eingeführt werden. Danach können die Benutzer auf diese Teams zugeordnet werden. Auch beim ersten Benutzer muss dies über die Datenbank durchgeführt werden. Der Admin auf dem Team kann dann weitere Benutzer über die Oberfläche hinzufügen.

## 7. Default Daten anlegen
Nach dem das Default Team angelegt ist, müssen noch alle möglichen Status, Stand, Ziele und Abteilungen angelegt werden. Der Einfachheit halber wurde hier auch auf HeidiSQL gesetzt. Die Daten müssen daher direkt in die Datenbank eingetragen werden ohne User Interface. Die Standard (Default) Daten dürfen sich auch nicht änder und müssen daher nur einmal für alle Teams angelegt werden.

Default Werte für die TOMs und die Auditfragen

* **AuditTomZiele**
* **AuditTomStatus**


Default Werte für die Datenweitergabe und Auftragsverarbeitung

* **DatenweitergabeGrundlagen**
* **DatenweitergabeStand**


Default Werte für das Verzeichnis für Verarbeitungstätigkeiten

* **VVTGrundlagen**
* **VVTPersonen**
* **VVTRisiken**
* **VVTStatus**

__Ab Version 2.X: Default Werte müssen auf das Team 'null' zugeordnet werden, damit diese auch in allen Mandanten korrekt angezeigt werden__

## 8. Datenbank verschlüsseln
ODC nutzt einen Halite Key für die Verschlüsselung der Datenbank. Legen Sie am Besten bereits vor der Verschlüsselung eine Aufgabe in der Tabelle "tasks" an. Starten Sie die erste Verschlüsselung der Datenbank über die Konsole. Wenn ein Value (z.B. Task) in der Datenbank vorhanden ist, wird automatisch ein .Halite.key erstellt. Wenn noch kein Eintrag in der Datenbank vorhanden ist, der Verschlüsselt werden soll, wird auch kein .Halite.key erstellt. Der Key wird dann bei der ersten Speicherung eines Eintrags in der ODC UI erstellt. Dafür muss jedoch das gesamte Root Verzeichnis des ODCs dem Webserver User (z.B. www-data) besitzen. 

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

## 9. NPM install und NPM run build
Alle statischen JavaScript Dokumente werden nachträglich heruntergeladen und mit WebPack verarbeitet. Für die Erstellung der CSS und JS Daten wird daher NodeJS auf dem Server benötigt. Der erste Durchlauf von npm install kann lange dauern und den Server zu 100% auslasen.
````
npm install
npm run build
````

## 10. Setup Pipeline starten
Nach dem der Setup abgeschlossen ist, noch die Pipeline starten damit noch fehlende Ordner erstellt und Berechtigungen angepasst werden. Es ist wichtig, dass der Cache und Log Ordner die korrekten Berechtigungen des Apache Benutzers haben, da Symfony in diese Ordner schreiben muss.
````
bash BranchPipeline.sh
````

## 11. Benutzer anlegen
Die Benutzer werden über den SSO Provider Verwaltet. Im ODC muss nur das Team angelegt werden und wenn der erste Benutzer eingetragen ist, dieser einem Team als Admin zugeordnet werden. Danach können weitere Admins über die Oberfläche eingeladen werden.

## 12. Server Hardening
Es liegt im Ermessen des Betreibers, den Server gegen Hackerangriffe zu schützen.

Nutzen Sie Server in einer private Cloud zu betreiben und die Angriffsvektoren so gering wie möglich zu halten. Setzten Sie eine Server Firewall und einen nginx Load Ballancer für eine bessere Verfügbarkeit ein. Installieren Sie auditd auf den Servern um mögliche Konfigurationsänderungen festhalten zu können. Nutzen Sie Fail2Ban für einen kontrollierteren SSH Zugriff auf den Servern Konfigurieren Sie ssh Key basierten SSH Zugriff