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
                - "8080:80"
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

> N.B: Le chemin n'est pas forcément absolu, il peut également être relatif.

Ainsi, toutes les modifications que vous effectuez dans votre dossier local sont automatiquement répercutées sur le dossier virtuel du container !

La deuxième apparition est : `data-volume:/var/lib/mysql`

Ici, on veut tout simplement lier le dossier `/var/lib/mysql` du container mysql_dev à `data-volume`.

Vous allez me dire, "Eh ! Mais j'ai pas ce dossier à la con sur ma machine, moi !".

Pas de panique ! Il s'agit d'une déclaration de **volume** (d'espace de stockage) **permanent**. En fait, on va créer un container qui fera office d'espace de stockage et qui sera lié au container mysql : 
    
    volumes:
        data-volume:

Ceci dans le but de ne pas **perdre** nos données (notamment celles qu'on a en base) à chaque fois qu'on relance l'environnement.

> **Une note importante** : Comment notre serveur web fait-il pour communiquer à la base de données ?

En effet, on va avoir deux containers qui sont totalement **isolés** qu'il va falloir lier.
C'est là qu'intervient le mot-clé `links` !

On lie le container relatif au serveur web à celui contenant mysql via le mot-clé `links`, tout simplement.

Maintenant que vous avez compris les instructions du fichier et son but, créons notre environnement.

### Utilisation
##### Basique
Vous retrouverez un fichier pour chaque environnement (dev, prod, etc.) dans le repository adéquat.

Avec l'aide de `docker-compose`, vous allez pouvoir créer votre environnement : 
`docker-compose -f mon_fichier.yml up -d`

> L'option -f permet de spécifier quel fichier on veut exécuter (par défaut sans l'option, la commande cherchera le fichier docker-compose.yml).

> L'option -d comme `detach` permettra à la commande de se lancer en background.

Je vous laisse regarder la doc de `docker-compose` pour avoir plus d'informations, mais basiquement, on va se servir des mots-clé suivants :
* up
* down
* logs

Le premier lancement risque de mettre un certain temps car il va récupérer les images en ligne (sur le docker hub, un genre de Github pour les images docker). Cependant, au second lancement, ce sera l'affaire de quelques secondes seulement.

##### Avancée
Il se peut que vous ayez à vous connecter au container pour en modifier son comportement. Typiquement, vous voulez modifier la configuration de votre serveur web en profondeur.

C'est très simple ! La commande `docker` vous permettra d'arriver à vos fins.

Récapitulons vite-fait les commandes utiles que nous fournit docker :
* `docker images` : Liste vos images
* `docker ps` : Liste les containers qui sont lancés (en cours)
* ... il en existe plein d'autres dont nous ne nous servirons pas.

`docker ps` nous donne des informations sur les containers en cours d'exécution. Si vous lancez cette commande maintenant, vous pouvez constater qu'on a deux containers qui sont relatifs à notre serveur web ainsi qu'à notre base de données.

Pour "entrer" dans un container, rien de plus simple : `docker exec -it NAME|CONTAINER_ID bash`.

Ciblez le container par son nom ou bien son ID.
La commande `exec` vous permet d'exécuter une commande particulière sur le container. Ici, on veut y associer un bash (grosso modo : une console).

Une fois connecté au container vous êtes libres de modifier ce que bon vous semble !

Enjoy 👍 