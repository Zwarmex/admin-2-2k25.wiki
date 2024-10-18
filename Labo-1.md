# Configuration globale

## Configuration Proxmox

Premièrement, il a fallu aller sur [https://hyp-01.lssystem.be](https://hyp-01.lssystem.be).

On a suivi les consignes et on a installé Proxmox avec GUI.

On a utilisé le disque de 8GB. On a utilisé l'ip 172.16.0.33/24 et le FQDN est donc hyp-stu-331.ephec.lab.

On s'est ensuite connecté en RDP à l'adresse 193.190.65.82:33893.

Pour se connecter il a fallu utilisé le login root et Linux PAM comme Realm. Le mot de passe est le mot de passe créé lors de l'installation du Proxmox.

## Création Linux Bridge

Nous avons ensuite créé les deux Linux Bridges.

![Capture d’écran 2024-10-15 103530](https://github.com/user-attachments/assets/6ff82e7d-9591-4e46-9c77-52cf08f3fc4d)

## Volume ZFS

Nous avons créé un volume ZFS et appliqué un RAID1 (MIRROR) sur les deux disques disponibles.

![Capture d’écran 2024-10-15 103608](https://github.com/user-attachments/assets/ed905c11-0a34-44c9-8739-32f5b28ac9d7)

Nous avons téléchargé Debian comme indiqué dans les consignes.

![Capture d’écran 2024-10-15 103633](https://github.com/user-attachments/assets/611c6b3b-2900-46e3-a4a6-e8985b1f8bd1)

## Création des 3 machines

Nous avons créé 3 machines virtuelles.

-   deb1 : 192.168.1.2 (VMBR1) Default Gateway : 192.168.1.1
-   deb2 : 192.168.2.2 (VMBR2) Default Gateway : 192.168.2.1
-   deb3 : 192.168.1.1 (VMBR1) & 192.168.2.1 (VMBR2) (Ajouter une interface manuellement après la création de la VM)

![Capture d’écran 2024-10-15 103703](https://github.com/user-attachments/assets/ac7a58b2-f6f0-402e-9eb4-99e36e65ce78)
![Capture d’écran 2024-10-15 103720](https://github.com/user-attachments/assets/894e7d20-33c2-44a0-bfcf-265289b5438a)
![Capture d’écran 2024-10-15 103755](https://github.com/user-attachments/assets/1b3eecee-adf6-4645-bd77-a44c70e19c01)
![Capture d’écran 2024-10-15 103813](https://github.com/user-attachments/assets/495d669e-555a-41d2-84ff-0cd597d8316b)
![Capture d’écran 2024-10-15 103831](https://github.com/user-attachments/assets/4c2dcb6d-efa9-421b-91f8-8b2ad476f603)

Sauf que pour deb 3, nous devons nous rendre dans l'onglet hardware afin d'ajouter une autre interface réseau (VMBR2)

![Capture d’écran 2024-10-15 103853](https://github.com/user-attachments/assets/e64fbca6-bc26-4d59-aaef-18a1acbecf81)
![Capture d’écran 2024-10-15 103906](https://github.com/user-attachments/assets/284e827d-5c49-4536-97fc-8e405e64fe84)

N.B. Nous avons rencontrer un problème lors de l'installation de système d'exploitation sur les vms. Nous vous conseillons d'installer GRUB lorsqu'il vous le demande car sans ça, la machine nous disait `loading from disk` indéfiniment.

## Etablissement connexion entre les trois machines

Afin que deb1 et deb2 puissent communiquer entre eux, nous devons effectuer quelques changements sur deb3 (qui se trouve dans les 2 réseaux).

1. Il faut aller configurer la deuxieme interface (ens19)

![Capture d’écran 2024-10-15 111151](https://github.com/user-attachments/assets/415c2607-9b64-43b6-b358-ea2ed7a383a9)

2. Autoriser l'ip forwarding pour que la machine puisse translater les paquets d'un réseau à un autre

![Capture d’écran 2024-10-15 111324](https://github.com/user-attachments/assets/a302bea6-6245-477c-9128-8491b82a5829)

Une fois ces deux choses faites, il faut redémarrer la VM afin que les changements s'actualisent.

Ping de deb2 vers deb1 :

![Capture d’écran 2024-10-15 111848](https://github.com/user-attachments/assets/abfd2a3e-9b1c-4c99-9008-6403d973325a)

Ping de deb1 vers deb2 :

![Capture d’écran 2024-10-15 111921](https://github.com/user-attachments/assets/fe00d6f7-ef55-4000-9027-7ac55286fc77)

# Acccès à internet

## Accès à internet deb3

Pour que les machines aient accès à internet, nous allons nous serveur de DEB3. Pour ce faire, nous allons rajouter une troisième interface réseau connectée directement à VMBR0.

![Capture d’écran 2024-10-15 120101](https://github.com/user-attachments/assets/19fc0c16-7d84-4697-a584-853e4117c219)

Nous allons configurer son ip comme suit :

![Capture d’écran 2024-10-15 121826](https://github.com/user-attachments/assets/04573b1a-3016-41f2-aa8d-1257863e253e)

Ce qui va permettre à la machine deb3 de pouvoir ping internet.

![Capture d’écran 2024-10-15 122441](https://github.com/user-attachments/assets/e87cfd22-0a6b-462b-8bbf-ef307b748a3e)

## Accès internet deb1 et deb2

Maintenant, nous devons faire en sorte que deb1 et deb2 puisse accéder à internet. Pour ce faire nous allons configurer la NAT sur deb3. Cette machine jouera le rôle de routeur :

### Installer iptables pour la NAT

Pour cela nous devons installer iptables, sauf que lorsqu'on essaye `apt install iptables` on reçoit une erreur disant qu'il ne peut pas localiser le package. En faisant des recherches sur internet on a vu qu'il fallait aller changer les liens dans `/etc/apt/source.list`.

<img width="1440" alt="Screenshot 2024-10-18 at 14 58 26" src="https://github.com/user-attachments/assets/b8771033-af1b-4a92-85ea-a2de805eb485">

### Mise en place DNS pour deb3 afin d'installer iptables

Lorsqu'on essaye de faire un `apt update` il nous dit qu'il ne peut pas joindre les ressources, on a donc ajouter un serveur dns dans `/etc/resolv.conf`

<img width="1440" alt="Screenshot 2024-10-18 at 14 51 47" src="https://github.com/user-attachments/assets/7e46ec2a-63a6-48dc-8ea9-ebba0bf98a7b">

On peut tester cela en faisant un ping vers google.com :

<img width="1438" alt="Screenshot 2024-10-18 at 14 52 22" src="https://github.com/user-attachments/assets/6e080e6c-e37a-4cb1-b15d-eaf519cdae74">

Donc, maintenant on a du DNS, on va donc essayer d'installer iptables `apt install iptables`

<img width="1440" alt="Screenshot 2024-10-18 at 15 02 38" src="https://github.com/user-attachments/assets/277a4b4d-b299-4360-954f-37fd5e932b30">

Ce qui fonctionne !!

Donc on va paramétrer la NAT en faisant ces commandes [1] :

-   `iptables -t nat -A POSTROUTING -o ens20 -j MASQUERADE` # ens20 correspond à l'interface d'où les paquets vont sortir
-   `iptables-save > /etc/iptables-rules.save` # Cela va permettre de sauvegarder notre configuration

Il nous reste plus qu'à faire en sorte qu'à chaque démarrage notre config soit présente on va donc rajouter cette ligne `post-up iptables-restore < /etc/iptables-rules.save` dans `/etc/network/interfaces`

Maintenant, testons :

Ping de deb1 vers internet :

<img width="1440" alt="Screenshot 2024-10-18 at 15 03 25" src="https://github.com/user-attachments/assets/0e492c6b-37fc-43f0-83be-b207767f2d1c">

Ping de deb2 vers internet :

<img width="1440" alt="Screenshot 2024-10-18 at 15 13 38" src="https://github.com/user-attachments/assets/615f66b7-bbbe-4398-a1f2-a0d17e7a7ef6">

# **Ressources utilisées**

[1] Consulté le 18-oct-24, https://neptunet.fr/trick-debian-nat/
