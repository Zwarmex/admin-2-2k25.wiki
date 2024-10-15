Premièrement, il a fallu aller sur [https://hyp-01.lssystem.be](https://hyp-01.lssystem.be).

On a suivi les consignes et on a installé Proxmox avec GUI.

On a utilisé le disque de 8GB. On a utilisé l'ip 172.16.0.33/24 et le FQDN est donc hyp-stu-331.ephec.lab.

On s'est ensuite connecté en RDP à l'adresse 193.190.65.82:33893.

Pour se connecter il a fallu utilisé le login root et Linux PAM comme Realm. Le mot de passe est le mot de passe créé lors de l'installation du Proxmox.

Nous avons ensuite créé les deux Linux Bridges.

Nous avons créé un volume ZFS et appliqué un RAID1 sur les deux disques disponibles.

Nous avons téléchargé Debian comme indiqué dans les consignes.

Nous avons créé 3 machines virtuelles.

- deb1 : 192.168.1.2
- deb2 : 192.168.2.2
- deb3 : 192.168.1.1 & 192.168.2.1 (Ajouter une interface manuellement après la création de la VM)