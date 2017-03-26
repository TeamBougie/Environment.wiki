Pour pouvoir récupérer l'environnement de travail à lier à votre code, vous devez modifier le `composer.json` de votre code.

    ...
    "repositories": {
        "Environment": {
            "type": "vcs",
            "url": "https://github.com/TeamBougie/Environment"
        }
    },
    ...
    "require": {
        "TeamBougie/Environment": "master"
    }

Bien entendu, vous pouvez modifier les "requirements" et choisir une autre branche que `master`.