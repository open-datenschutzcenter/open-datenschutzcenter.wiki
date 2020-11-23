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

### 3.1. Apache Konfiguration
Für den Apache Server wird noch eine VirtualHost Config benötigt.

Symfony benötigt die Option **FollowSymLinks **und **mod_rewrite** aktivert. Natürlich wird auch eine **SSL Verschlüsselung** empfohlen.

[Apache2 VirtualHost Config](https://github.com/H2-invent/open-datenschutzcenter/wiki/Apache-Config-f%C3%BCr-den-Datenschutzcenter)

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

## 6. Default User anlegen
Der Open-Datenschutzcenter ist Mandaten fähig (Team). Dafür muss vor der ersten Nutzung ein Default Team und ein Default Benutzer angelegt werden. Dies ist aktuell nur in der Datenbank über z.B. phpmyAdmin oder Dotrine möglich.

* **Default Team id: 1**
* **Default User id: 1**
* **Dein Team id: 2**

__Ab Version 2.X ist es nicht mehr notwendig eigene Default Teams und User anzulegen, da hier das Team 'null' als Default genutzt wird.__

Nutzen Sie dafür HeidiSQL oder phpMyAdmin um in jeder Tabelle einen neuen Eintrag zu erstellen. Es handelt sich dabei um die Tabellen Fos_user und Team. Es muss erst das Team angelegt werden und dann der User.

Durch die Default User und das Default Team können später Vorlagen und Formulare in weitere Teams übernommen und importiert werden. Daher ist es auch aus Sicherheitsgründen wichtig, den User und das Team mit der id=1 nur für die Default Werte zu nutzen, da sonst alle weiteren Teams darauf zugreifen können.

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
ODC nutzt einen Halite Key für die Verschlüsselung der Datenbank. Starten Sie die erste Verschlüsselung der Datenbank über die Konsole. Die Datenbank kann mit Hilfe des Halite Keys wieder entschlüsselt werden.

Verschlüsseln der Datenbank
````
php bin/console doctrine:encrypt:database
````

Entschlüsseln der Datenbank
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
Der Default user kann nicht für die Anmeldung im ODC verwendet werden. Daher muss noch erst ein Benutzer über die Konsole erstellt werden. Danach können die weiteren Benutzer im ODC eingeladen werden.

````
php bin/console fos:user:create
php bin/console fos:user:enable <username>
````

Danach musst du dich noch zu dem "Dein Team" über die mySQL Verwaltung hinzufügen. Dafür gehst du in die Tabelle fos_user und dann wählst du bei Team und Admin das entsprechende Team aus.

## 12. Server Hardening
Es liegt im Ermessen des Betreibers, den Server gegen Hackerangriffe zu schützen.

Nutzen Sie Server in einer private Cloud zu betreiben und die Angriffsvektoren so gering wie möglich zu halten. Setzten Sie eine Server Firewall und einen nginx Load Ballancer für eine bessere Verfügbarkeit ein. Installieren Sie auditd auf den Servern um mögliche Konfigurationsänderungen festhalten zu können. Nutzen Sie Fail2Ban für einen kontrollierteren SSH Zugriff auf den Servern Konfigurieren Sie ssh Key basierten SSH Zugriff