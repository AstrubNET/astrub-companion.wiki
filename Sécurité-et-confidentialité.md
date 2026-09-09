# Sécurité et confidentialité

## Le Companion peut-il voler un compte Dofus ?

Le code officiel ne contient aucun mécanisme destiné à voler ou utiliser un compte. Il ne lit pas :

- l’identifiant ou le mot de passe Ankama ;
- les cookies ou jetons de session ;
- le formulaire de connexion ;
- la mémoire du processus Dofus ;
- les fichiers du jeu ;
- le chat ou l’inventaire complet.

Il ne se connecte jamais à la place du joueur, ne contrôle ni la souris ni le clavier et n’injecte aucun paquet.

Cette affirmation concerne les releases du dépôt officiel. Une copie modifiée distribuée ailleurs pourrait être différente : téléchargez uniquement depuis `AstrubNET/astrub-companion`.

## Capture réseau

Le filtre est limité au trafic TCP du port `5555`. Les paquets transitent brièvement en mémoire. Les messages non reconnus sont abandonnés et aucun fichier `.pcap` ou `.pcapng` n’est enregistré.

## Adresse IP

Comme pour toute requête HTTPS, Cloudflare et l’hébergeur voient techniquement l’adresse IP. L’API d’exemple ne l’enregistre pas dans sa base applicative. Les journaux d’infrastructure dépendent toutefois de la configuration de Cloudflare et de l’hébergeur.

Consultez également [[Données envoyées]] et [SECURITY.md](https://github.com/AstrubNET/astrub-companion/blob/main/SECURITY.md).