Pour pouvoir récupérer l'environnement de travail à lier à votre code, vous devez modifier le `composer.json` de votre projet de la sorte :

    ...
    "repositories": {
        "Environment": {
            "type": "vcs",
            "url": "https://github.com/TeamBougie/Environment"
        }
    },
    "require": {
        "TeamBougie/Environment": "dev-master"
    },
    "scripts": {
        "post-install-cmd": [
            "test -d vendor/TeamBougie/Environment && ln -s ./vendor/TeamBougie/Environment Environment"
        ]
    }
    ...

Bien entendu, vous pouvez modifier la branche requise dans la rubrique `require` et choisir une autre valeur que `dev-master`.

Le script exécuté après l'appel de la commande `composer install` va créer un lien symbolique qui vous permettra d'accéder au dossier `Environment` directement à la racine de votre projet, au lieu d'avoir à le chercher dans `vendor/TeamBougie/Environment` à chaque fois.