# Installation macOS

## Prérequis

- une version récente de macOS ;
- droits administrateur pendant l’installation ;
- Python 3 et l’outil système `tcpdump` ;
- connexion Internet ;
- Dofus installé.

## Installation

1. Téléchargez `Astrub-Companion-macOS.zip` depuis la [dernière release](https://github.com/AstrubNET/astrub-companion/releases/latest).
2. Décompressez entièrement l’archive.
3. Faites un clic droit sur `Installer.command`, puis choisissez **Ouvrir**.
4. Si macOS refuse encore l’ouverture, allez dans **Réglages Système > Confidentialité et sécurité**, descendez jusqu’à la section **Sécurité**, puis cliquez sur **Ouvrir quand même** en face de `Installer.command`.
5. Confirmez avec votre mot de passe ou Touch ID.
6. Choisissez votre serveur Dofus et terminez l’installation.

Le service est ensuite chargé automatiquement au démarrage du Mac.

## Erreur « privilèges d’accès nécessaires »

Cette erreur signifie que le fichier n’a pas son droit d’exécution Unix. Les archives **1.1.2 et suivantes** corrigent automatiquement ce problème.

Pour réparer une ancienne archive, ouvrez Terminal dans le dossier décompressé et exécutez :

```bash
chmod +x *.command *.sh
./Installer.command
```

Autre méthode : écrivez `chmod +x ` avec un espace, faites glisser `Installer.command` dans Terminal, puis appuyez sur Entrée.

## Gatekeeper

Le bouton **Ouvrir quand même** apparaît normalement après une première tentative d’ouverture. Ne désactivez jamais globalement Gatekeeper et téléchargez uniquement la release officielle.

Voir aussi [[Dépannage]] et [[Sécurité et confidentialité]].