# Environnement Docker

### Environnement de développement
##### Exemple de fichier de déploiement d'environnement de dev (docker-compose.yml) :


    version: "3"
    services:
        web:
            image: richarvey/nginx-php-fpm
            container_name: webserver_dev
            links:
                - database
            volumes:
                - "/Users/thomas/GitHub/TeamBougie:/var/www/html/"
            ports:
                - "80:80"
        database:
            image: mysql
            container_name: mysql_dev
            volumes:
                - data-volume:/var/lib/mysql
            environment:
                - MYSQL_ROOT_PASSWORD=root
    volumes:
        data-volume:

### Explications

Ce fichier va permettre de **créer** / **lancer** votre environnement de travail.

**Au premier lancement**, il va récupérer 2 images :
* richarvey/nginx-php-fpm
* mysql

Ces images correspondent respectivement au serveur web NGINX configuré avec PHP 7.x et FPM, ainsi qu'à la base de données MySQL. Ces deux images seront stockées sur votre machine et visibles via la commande suivante : `docker ps images`