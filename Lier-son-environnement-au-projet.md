Pour pouvoir récupérer l'environnement de travail à lier à votre code, vous devez modifier le `composer.json` de votre code.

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