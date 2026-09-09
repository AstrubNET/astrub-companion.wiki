# Contribuer

Les contributions sont bienvenues : corrections, documentation, compatibilité, tests et amélioration de la confidentialité.

## Avant de commencer

1. consultez les issues existantes ;
2. créez une branche dédiée ;
3. gardez la capture strictement passive ;
4. ne collectez aucune donnée de compte ;
5. n’ajoutez aucune automatisation de clics ou d’actions en jeu ;
6. ajoutez ou adaptez les tests ;
7. expliquez clairement le changement dans la pull request.

## Vérifications locales

```bash
python3 -m py_compile macos/astrub_companion.py windows/astrub_companion.py
bash -n macos/*.command macos/*.sh
php -l api/public/api/companion/prices.php
php -l api/public/api/companion/servers.php
```

GitHub Actions vérifie également la syntaxe et construit l’exécutable Windows.

Consultez [CONTRIBUTING.md](https://github.com/AstrubNET/astrub-companion/blob/main/CONTRIBUTING.md).