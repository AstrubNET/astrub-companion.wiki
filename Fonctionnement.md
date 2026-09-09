# Fonctionnement

Astrub Companion écoute localement le trafic TCP utilisant le port de jeu `5555`. Il ne sollicite pas les serveurs Ankama et n’envoie aucun paquet vers eux.

## Événements reconnus

Selon les messages effectivement reçus par le client, le Companion peut reconnaître :

- la consultation détaillée d’un objet en HDV ;
- certaines mises en vente ;
- certaines modifications de prix ;
- certains achats confirmés.

Seules les offres de quantité **×1** sont actuellement transmises.

## Traitement

1. Dofus reçoit une réponse réseau après une action du joueur.
2. Npcap sous Windows ou `tcpdump` sous macOS remet le paquet au Companion.
3. Le programme reconstitue le flux TCP et cherche uniquement les séquences HDV documentées.
4. Les messages sans rapport avec un prix utile sont abandonnés.
5. Une contribution structurée est placée dans une file SQLite locale.
6. Elle est envoyée en HTTPS à Astrub.net.
7. Après acceptation, elle est supprimée de la file locale.

Aucun fichier PCAP n’est produit et aucun parcours automatique de l’HDV n’est effectué.