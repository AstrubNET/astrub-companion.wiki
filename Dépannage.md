# Dépannage

## Aucun prix n’est transmis

Vérifiez :

1. que Dofus est lancé ;
2. que le bon serveur a été choisi ;
3. que vous consultez le détail d’un objet en HDV ;
4. qu’une offre ×1 existe ;
5. que le Companion est en cours d’exécution ;
6. que la connexion à Astrub.net fonctionne.

Ouvrir seulement une catégorie ne transmet généralement pas tous les prix.

## Windows : aucune interface capturée

- vérifiez que Npcap est installé ;
- relancez l’installateur en tant qu’administrateur ;
- redémarrez Windows après l’installation de Npcap ;
- vérifiez que l’antivirus n’a pas mis l’exécutable en quarantaine.

## macOS : “Installer.command” non ouvert

Faites un clic droit sur le fichier, puis **Ouvrir**. Utilisez uniquement l’archive officielle. Ne désactivez pas globalement les protections de macOS.

## Erreur HTTP 401

Les versions anonymes actuelles ne nécessitent pas de token. Vérifiez que vous n’utilisez pas une ancienne configuration ou un ancien client.

## Erreur HTTP 422

La contribution a été refusée par validation : prix nul ou hors limites, serveur/objet inconnu, quantité différente de 1, date incorrecte ou champ non accepté. Les versions récentes mettent les événements définitivement invalides en quarantaine afin de ne pas bloquer toute la file.

## Too Many Requests / HTTP 429

Le serveur protège l’API contre les abus. Le Companion conserve la contribution dans sa file locale et retente plus tard avec temporisation.

## Demander de l’aide

Consultez [[Signaler un problème]]. Ne joignez jamais publiquement un fichier PCAP, une base `queue.sqlite3` ou une configuration contenant un secret.