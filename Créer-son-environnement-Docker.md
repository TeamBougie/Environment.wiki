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
                - "/chemin/vers/dossier/projet:/var/www/html/"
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

Ces images correspondent respectivement au **serveur web** NGINX configuré avec PHP 7.x et FPM, ainsi qu'à la **base de données** MySQL. Ces deux images seront **stockées** sur votre machine et seront visibles via la commande suivante : `docker ps images`.

Le principe de docker est le suivant : on a une image qu'on build/run dans un container. Pour une même image, on peut créer plusieurs containers.

On peut faire l'analogie suivante, qui vous sera peut-être plus parlante : Imaginez une classe Image. 
On instancie cette classe et au lieu d'avoir un objet Image on aura, ce qu'on appelle dans le jargon, un container basé sur cette image. 
Il va de soi qu'une classe peut être instanciée x fois.
Donc, pour une image, plusieurs containers.

Observons le fichier et plus particulièrement les notations `volumes`.

La première occurrence est la suivante : `"/chemin/vers/dossier/projet:/var/www/html/"`.

Cette notation va permettre de "**mapper**" un dossier de votre machine à un dossier "virtuel" du container.
Ici, on associe le chemin local : `/chemin/vers/dossier/projet` au chemin du container (webserver_dev) : `/var/www/html/`.

Ainsi, toutes les modifications que vous effectuez dans votre dossier local sont automatiquement répercutées sur le dossier virtuel du container !

La deuxième apparition est : `data-volume:/var/lib/mysql`

Ici, on veut tout simplement lier le dossier `/var/lib/mysql` du container mysql_dev à `data-volume`.

Vous allez me dire, "Eh ! Mais j'ai pas ce dossier à la con sur ma machine, moi !".

Pas de panique ! Il s'agit d'une déclaration de **volume** (d'espace de stockage) **permanent**. En fait, on va créer un container qui fera office d'espace de stockage et qui sera lié au container mysql.

Ceci dans le but de ne pas **perdre** nos données (notamment celles qu'on a en base) à chaque fois qu'on relance l'environnement.

Une note importante : Comment notre serveur web fait-il pour communiquer à la base de données ?

Bonne question ! C'est là qu'intervient le mot-clé `links` !

En effet, on va avoir deux containers qui sont totalement isolés qu'il va falloir lier. Grâce à `links`, tout simplement.