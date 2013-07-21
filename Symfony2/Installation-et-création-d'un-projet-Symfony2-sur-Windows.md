## Installation de composer

### Installation global de composer

http://stackoverflow.com/questions/12059397/is-there-any-way-to-install-composer-globally-on-windows

Créer un répertoire pour accueillir composer, par exemple :
`C:\composer\bin`

En invite de commande se rendre dans le répertoire créé et lancer :
````
cd composer
cd bin
php -r "eval('?>'.file_get_contents('http://getcomposer.org/installer'));"
````

Ajouter le répertoire à votre variable d'environnement `PATH`.

Créer dans ce répertoire un fichier nommé `composer.bat`

Ajouter les lignes suivantes à l’aide de votre éditeur de texte favoris :
````
@ECHO OFF
php "%~dp0composer.phar" %*
````

### Création d’un nouveau projet Symfony
http://symfony.com/fr/doc/current/book/installation.html

Ouvrir l’invite de commande et se placer dans votre répertoire de travail (Workspace) :
````
cd workspace
composer create-project symfony/framework-standard-edition repertoire-projet/ 2.3.1
````

> /!\ Si vous rencontrez l’erreur suivante :
> “You must enable the openssl extension to download files via https”
> Rendez-vous dans `C:\wamp\bin\php\php5.*.*\php.ini` et dé-commenter la ligne suivante :
`extension=php_openssl.dll`


Vous entrez alors en mode interactif, si vous n’avez pas de configuration particulière appuyer sur entrée pour chacune des demandes, ceci laissera les valeurs par défaut.

Votre projet est maintenant installé.

### Configurer un virtual host (hote virtuel)

Editer votre fichier vhost:
`C:\wamp\bin\apache\conf\extra\httpd-vhosts.conf`

Exemple de configuration en remplaçant *projet* par le nom de votre projet
````
<VirtualHost *:80>
  ServerAdmin webmaster@projet
  DocumentRoot "C:\workspace\projet\web"
  ServerName projet
    <Directory "C:\workspace\projet\web">
      Options Indexes FollowSymLinks MultiViews
      Options -Indexes
      AllowOverride All
      Order allow,deny
      allow from all
    </Directory>
  ErrorLog "logs/projet-error.log"
  CustomLog "logs/projet-access.log" common
</VirtualHost>
````
Redémarrer les services Wamp.

Editer le fichier *hosts*:
`C:\WINDOWS\system32\drivers\etc`

et ajouter la ligne suivante:
`127.0.0.1 projet`


## Installation de Git
