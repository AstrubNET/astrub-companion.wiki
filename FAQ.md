# Foire aux questions

## Est-ce gratuit et open source ?

Oui. Le projet est publié sous licence MIT et le code des deux plateformes est lisible publiquement.

## Faut-il un compte Astrub.net ?

Non. La contribution est anonyme et aucun token n’est requis dans la version publique.

## Est-ce un bot ?

Non. Le Companion ne clique pas, ne déplace pas le personnage, n’achète rien et ne fabrique aucun paquet. Il observe uniquement certaines réponses déjà reçues par le client.

## Peut-il pirater mon compte ?

La version officielle ne lit pas les identifiants, mots de passe, cookies, jetons, mémoire ou fichiers Dofus et ne se connecte pas à votre place. Elle ne contient donc pas les mécanismes nécessaires à une prise de contrôle du compte. Cette garantie ne peut naturellement pas couvrir une copie modifiée provenant d’un tiers.

## Enregistre-t-il mon trafic ?

Non. Aucun PCAP n’est créé. Les paquets sont traités brièvement en mémoire, puis abandonnés.

## Voit-il mes sites Internet et mes emails ?

Le moteur lance la capture avec le filtre `tcp port 5555`, puis ne reconnaît que des structures HDV précises. Il n’analyse pas le trafic web, les emails ou les autres applications.

## Pourquoi seulement les prix ×1 ?

Les lots ×10 et ×100 ont parfois un prix unitaire différent. Ils sont ignorés pour éviter les mélanges et les comparaisons trompeuses.

## Récupère-t-il toute une catégorie ?

Non. Dofus ne transmet généralement le prix détaillé qu’après consultation d’un objet. Le Companion refuse d’automatiser cette navigation.

## Que se passe-t-il si Astrub.net est indisponible ?

La contribution structurée est conservée localement dans SQLite, puis réessayée ultérieurement. Aucun paquet brut n’est conservé.

## Pourquoi Npcap est-il nécessaire ?

Windows ne fournit pas directement l’équivalent de `tcpdump`. Npcap permet la capture passive nécessaire. Il reste un logiciel séparé avec sa propre licence.

## Puis-je arrêter le Companion ?

Oui. Les archives contiennent des commandes de pause, reprise, statut et désinstallation.

## Y a-t-il un risque de bannissement ?

Le programme n’automatise aucune action, mais aucune garantie juridique ou contractuelle de risque nul ne peut être donnée. Consultez [[Limites connues]].

## Où télécharger sans risque ?

Uniquement depuis la [page Releases officielle](https://github.com/AstrubNET/astrub-companion/releases/latest).