Auf Grund der Composer Abhängigkeiten wird ein Webspace für den Betrieb der Webanwendung nicht empfohlen. Enterprise bedeutet, dass ODC als Manadatenlösung und interne Webanwendung betrieben werden kann. Die Verwaltung, Updates und Wartung muss durch die Zuständige und Verantwortliche Person durchgeführt werden.

**Mindestanforderungen an den Server:**
* 2 GB RAM
* 1 v-CDU
* 30 GB Festplatte
* SSH Zugriff
* SSL Zertifikat
* Apache2 Server
* MySQL/MariaDB Server
* NodeJS 12.X und NPM für npm install und npm run build
* OAuth2 Server (Ab Version 2.X) __(KeyCloak Server)__

Ab Version 2.X ist es erforderlich, einen OAuth2 Server zur Verfügung zu stellen. Die Version 1.X basiert auf dem bekannten FOS-User Bundle für Symfony, das nicht mehr Supportet und ab Symfony 5 nicht mehr unterstütz wird. Daher sind wir mit allen Anwendungen auf Keycloak umgezogen. Wir empfehlen daher auch einen Umzug auf einen Keycloak Server.