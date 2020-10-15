Für den Datenschutzcenter wird eine Standard VirtualHost Config im Apache benötigt.

In Symofny ist es möglich env.local Variablen über den Apache Server bereit zustellen. Dafür haben wir uns hier nicht entschieden, sondern alle Variablen in einer eigene env.local beschrieben.

        <VirtualHost *:443>

        ServerAdmin info@example.de
        DocumentRoot /var/www/open-datenschutzcenter/public/

        <Directory /var/www/open-datenschutzcenter/public>
        Options FollowSymLinks
        AllowOverride All
        Order Allow,Deny
        Allow from All
        </Directory>

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
        ServerName example.de
        ServerAlias www.example.de
        </VirtualHost>


