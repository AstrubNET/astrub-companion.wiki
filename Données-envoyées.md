# Données envoyées

Une contribution peut contenir uniquement :

- l’identifiant numérique générique de l’objet ;
- le prix unitaire observé ;
- l’identifiant du serveur choisi ;
- la quantité, actuellement toujours égale à 1 ;
- le type d’observation : consultation, achat, vente ou modification ;
- la date de capture ;
- un UUID aléatoire d’événement ;
- un UUID aléatoire propre à l’installation.

L’UUID d’installation n’est dérivé ni du matériel, ni du compte Windows/macOS, ni du compte Ankama. L’API le transforme en empreinte avant stockage.

## Données exclues

Le Companion n’envoie pas :

- identifiant ou mot de passe Ankama ;
- pseudo ou nom de personnage ;
- adresse électronique ;
- adresse MAC ou numéro de série ;
- captures d’écran ;
- messages du chat ;
- inventaire complet ;
- paquets réseau bruts ;
- identifiants techniques `object_uid` et `offer_id`.

La référence normative est [PRIVACY.md](https://github.com/AstrubNET/astrub-companion/blob/main/PRIVACY.md).