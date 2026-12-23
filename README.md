# TP_WACHIE_GRT5_initiale
# TP VoIP : déploiement d'un réseau VoIP d'entreprise

**Auteur :** WACHIE SIMO ANGE GLADYS, GRT5

Simulation GNS3 d'un réseau VoIP d'entreprise : VLAN voix et données, routage inter-VLAN, DHCP, serveur Asterisk, softphones Linphone et analyse du protocole SIP avec Wireshark.

## Livrable complet

L'archive du projet (simulation, images Docker, rapport) est dans l'onglet **Releases**, version **v1.0**. Le rapport est aussi disponible dans ce dépôt.

## Exécution (Linux, GNS3 2.2.63, Docker)

1. Télécharger l'archive dans Releases et l'extraire.
2. Charger les images : `docker load -i images_tp_voip.tar.gz`
3. Activer les modules : `sudo modprobe -a 8021q sch_prio cls_u32`
4. Dans GNS3 : File > Import portable project, puis choisir `TP_VoIP_WACHIE.gns3project`.
5. Démarrer tous les équipements et attendre une minute.
6. Sur PC1, lancer `linphonec` puis : `soundcard use files` et `register sip:101@192.168.30.10 sip:192.168.30.10 Voip101`
7. Sur PC2 : même chose avec `102` et `Voip102`.
8. Sur PC1 : `call 102`. Sur PC2 : `answer`.

Autres numéros : **600** (file d'attente, agents 103 et 104) et **700** (conférence).

## Si des adresses IP manquent

- Routeur : `sh /etc/voip/start.sh`
- Serveur : `sh /etc/asterisk/net.sh` (puis `asterisk` s'il est arrêté)
- PC : `sh /etc/network/voip.sh`

## Contenu du dépôt

- Rapport de projet (PDF)
- `TP_VoIP_WACHIE.gns3project` : projet GNS3 exporté
- Dockerfiles des images (poste, serveur, routeur)
