# Foire aux questions

## macOS indique que je n’ai pas les privilèges nécessaires. Pourquoi ?

Le fichier `Installer.command` n’a pas son droit d’exécution Unix. Téléchargez la version 1.1.2 ou suivante, ou lancez `chmod +x *.command *.sh` depuis le dossier décompressé avant d’exécuter `./Installer.command`.

## Où se trouve « Ouvrir quand même » sur Mac ?

Après une première tentative d’ouverture, allez dans **Réglages Système > Confidentialité et sécurité**, descendez jusqu’à **Sécurité**, puis cliquez sur **Ouvrir quand même**. Confirmez avec votre mot de passe ou Touch ID.

## Est-ce gratuit et open source ?

Oui. Le projet est publié sous licence MIT et le code des deux plateformes est public.

## Faut-il un compte Astrub.net ?

Non. La contribution est anonyme et aucun token n’est requis.

## Est-ce un bot ?

Non. Le Companion ne clique pas, ne déplace pas le personnage, n’achète rien et n’émet aucun paquet vers Ankama.

## Peut-il pirater mon compte ?

La version officielle ne lit pas les identifiants, mots de passe, cookies, jetons, mémoire ou fichiers Dofus et ne se connecte pas à votre place. Cette garantie ne couvre pas les copies modifiées distribuées par des tiers.

## Enregistre-t-il mon trafic ?

Non. Les paquets sont traités brièvement en mémoire et aucun fichier PCAP n’est créé.

## Pourquoi seulement les prix ×1 ?

Les lots ×10 et ×100 peuvent avoir une tarification différente. Ils sont ignorés pour préserver la cohérence des prix unitaires.

## Récupère-t-il toute une catégorie ?

Non. Un prix est généralement reçu lors de la consultation détaillée d’un objet. Le Companion n’automatise jamais la navigation dans l’HDV.

## Que se passe-t-il si Astrub.net est indisponible ?

La contribution structurée est conservée localement dans SQLite puis retentée plus tard. Les paquets bruts ne sont pas conservés.

## Y a-t-il un risque de bannissement ?

Le programme n’automatise aucune action, mais aucune garantie de conformité aux règles d’Ankama ou de risque nul ne peut être donnée.

## Où télécharger sans risque ?

Uniquement depuis la [page Releases officielle](https://github.com/AstrubNET/astrub-companion/releases/latest).