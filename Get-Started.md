# An alle netten Leute, die gerne E-Mails schreiben

Wir sind immer offen für Verbesserungen und Hinweise zu Fehlern und Problemen bei der Installation. Bei Unterstützung bei der Installation stehen wir gerne mit unserem technischen Know-How als Dienstleitung zur Verfügung.

Beim Open-Datenschutzcenter handelt sich um eine PHP Symfony Anwendung bei der die Benutzerverwaltung vom Keycloak übernommen wird. **Folgende Komponenten werden benötigt: Debian 11, PHP8.2, Node 16, MariaDB 10.5, Java 11-15, Keycloak 14.x-21.x**

Da wir nicht die Zeit haben kostenlos eine Doku zu erstellen, die sehr viel Zeit benötigt, damit alle einfach dies kostenlos nutzen können gibt es eine Docker Installation. Man muss sich mit Docker und Co auskennen, damit dies geht.

**Alle netten Leute**, die uns per E-Mail darauf Hinweisen wie schlecht die Doku ist und unfähig unsere Entwickler sind, können gerne ihre eigene Zeit aufwenden und an diesem Projekt mitarbeiten und eine gute Dokumentation schreiben.
Wir haben diese Zeit leider nicht, da wir neue Funktionen entwickeln, testen und installieren.

**Um klarzustellen:** Open Source bedeutet nicht kostenlos. Open Source bedeutet es können Änderungen im Programm gemacht werden, es besteht keine Bindung zu den Entwicklern. Alle Datenschutzbeauftrage die ein paar Euros oder die Zeit für eine Installation sparen wollen und alles kostenlos nutzen wollen sind auf dem Holzweg.

# Docker Installation
Zum Testen des Open Datenschutzcenters steht eine fertige Docker-Compose Installation zur Verfügung.

## Installation
* Installieren Sie das Open-Datenschutzcenter indem Sie __sudo bash installDockerUbuntu.sh__ bzw. __sudo bash installDockerDebian.sh__ ausführen
* Falls docker und docker-compose bereits manuell installiert wurden, führen sie __sudo bash installOdcDocker.sh__ aus. __Wichtig dafür ist, dass Docker und Docker-Compose in der aktuellen Version und nicht aus den Debian bzw. Ubuntu Repositories installiert wurden, da dort immer eine ältere Version installiert wird.__