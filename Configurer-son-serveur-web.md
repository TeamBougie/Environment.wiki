En supposant que vous avez lancé votre environnement avec la commande `docker-compose`, vous devriez voir vos containers actifs grâce à la commande suivante : `docker ps`.

Connectez-vous à votre serveur web de cette façon : `docker exec -it webserver_dev bash`

Tapez les commandes suivantes
*  `cd /etc/nginx/sites-available/`
*  `cp default.conf default.conf.old`

Remplacez le fichier `default.conf` avec [celui-ci](https://github.com/TeamBougie/Environment/blob/master/config/default.conf) grâce à cette commande : 

`cp -f /var/www/html/Environment/config/default.conf .`

Relancez **nginx** avec la commande `supervisorctl restart nginx` ou bien redémarrez votre container et les changements devraient être effectifs.

RDV sur `http://localhost:8080/app_dev.php`