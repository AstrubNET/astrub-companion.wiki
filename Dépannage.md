# Dépannage

## macOS : « privilèges d’accès nécessaires »

Téléchargez de préférence la version **1.1.2 ou suivante**, qui préserve les droits d’exécution. Pour réparer une ancienne archive, ouvrez Terminal dans son dossier puis lancez :

```bash
chmod +x *.command *.sh
./Installer.command
```

## macOS bloque Installer.command

1. tentez une première ouverture par clic droit puis **Ouvrir** ;
2. ouvrez **Réglages Système > Confidentialité et sécurité** ;
3. descendez jusqu’à la section **Sécurité** ;
4. cliquez sur **Ouvrir quand même** en face de `Installer.command` ;
5. confirmez avec votre mot de passe ou Touch ID.

Ne désactivez pas globalement Gatekeeper.

## Aucun prix n’est transmis

Vérifiez que Dofus est lancé, que le bon serveur est configuré, que le Companion fonctionne et que vous consultez le détail d’un objet disposant d’une offre ×1. Ouvrir seulement une catégorie ne fournit généralement pas tous les tarifs.

## Windows : aucune capture

Vérifiez que Npcap est installé, redémarrez Windows après son installation et contrôlez que l’antivirus n’a pas placé l’exécutable en quarantaine.

## HTTP 422

Le prix, la date, la quantité, le serveur ou l’objet a été refusé par validation. Un événement définitivement invalide est placé en quarantaine pour ne pas bloquer toute la file.

## HTTP 429

L’API protège le service contre les rafales. La contribution structurée reste dans la file locale et sera retentée plus tard.

## Demander de l’aide

Consultez [[Signaler un problème]]. Ne publiez jamais de PCAP, de base `queue.sqlite3`, de secret ou de configuration non nettoyée.