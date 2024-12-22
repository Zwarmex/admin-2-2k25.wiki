# Prérequis

Pour pouvoir effectuer ce laboratoire, vous avez besoin d’une infrastructure Proxmox fonctionnelle. Vous devez donc avoir un cluster de deux hôtes Proxmox sur lequel il est possible de déployer des serveurs virtuels ayant une connectivité internet.

# Installation

## Choix technologiques

LibreNMS est une application web déployable de [plusieurs façon différentes](https://docs.librenms.org/Installation/Install-LibreNMS/) :

-   En installant et configurant les package ad-hoc sur une distribution Linux
    -   Ubuntu
    -   Centos
    -   Debian
-   En déployant un container docker sur un serveur docker Linux
-   En adaptant l’OVA ou le fichier docker pour le déployer directement sur votre proxmox

## Installation de Docker

De notre côté nous avons choisi de partir sur un machine CentOS et de passer par docker. Pour cela, après avoir installer et configurer votre machine CentOS, vous devez installer [docker](https://docs.docker.com/engine/install/centos/).

Si vous ne partez pas d’une installation propre nous vous conseillons de désinstaller toutes les dépendances déjà existante de docker :

```bash
sudo dnf remove docker \
                  docker-client \
                  docker-client-latest \
                  docker-common \
                  docker-latest \
                  docker-latest-logrotate \
                  docker-logrotate \
                  docker-engine
```

Ensuite vous devez réinstaller docker :

```bash
sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Puis vous devez démarrer Docker Engine `sudo systemctl enable --now docker`

Et vous pouvez vérifier votre installation : `sudo docker run hello-world`

## Installation de LibreNMS sous docker

Nous nous sommes permis de demander à notre collègue GPT de nous expliquer ce qu’était LibreNMS, de nous donner les points auxquels il faut faire attention et de nous donner un petit manuel d’utilisation que vous retrouverez [ici](https://chatgpt.com/share/6767f16f-4438-8004-89f6-70f2f19f1597).

Si tout est bon, on peut commencer à entrer dans le vif du sujet : **[Installer LibreNMS](https://docs.librenms.org/Installation/Docker/)**

Vous allez télécharger et dézipper le projet :

```bash
mkdir librenms
cd librenms
wget https://github.com/librenms/docker/archive/refs/heads/master.zip
unzip master.zip
cd docker-master/examples/compose
```

Une fois dans le dossier `docker-master/examples/compose` vous allez modifier le mot de passe mysql dans le fichier .env

<img width="293" alt="Screenshot 2024-12-22 at 11 40 21" src="https://github.com/user-attachments/assets/c9cd1ae4-d0eb-489d-9173-5eb9db58cfce" />
<img width="348" alt="Screenshot 2024-12-22 at 11 40 26" src="https://github.com/user-attachments/assets/7ac82372-524c-43f0-b766-e6abc37d8b12" />

Dès que cela sera fait vous pouvez lancer votre container docker `sudo docker compose -f compose.yml up -d`

Vous pouvez à présent vous rendre sur `http://localhost:8000` pour terminer la configuration. (Il vaut mieux utiliser l’adresse ip de la machine plutôt que localhost).

Quand vous serez sur le site vous devrez créer un compte administrateur (username, password, email). Puis vous serez redirigé sur le Dashboard de libreNMS.

<img width="1407" alt="Screenshot 2024-12-22 at 11 54 45" src="https://github.com/user-attachments/assets/53fa1d03-63e3-4fec-9f28-f4f7af851b6b" />

## Activation SNMP sur les serveurs Proxmox

Afin de rajouter nos serveurs Proxmox dans LibreNMS, nous devons activer SNMP sur les serveurs proxmox.
Pour ce faire vous allez vous rendre sur le terminal de votre serveur et installer SNMP :

```bash
apt update
apt install snmp snmpd -y
```

Lorsque SNMP sera télécharger vous devrez vous rendre sur le fichier `nano /etc/snmp/snmpd.conf`.
Vous allez maintenant ajouter / modifier ces lignes :

```bash
agentAddress udp:161
createUser <USERNAME> SHA <PASSWORD> AES <ENCRYPTION_PASSWORD>
rouser <USERNAME> priv
sysLocation "Proxmox Server"
sysContact admin@domain.com
```

**<USERNAME\>** : Nom d'utilisateur SNMP (ex. `snmpadmin`)

**SHA** : Méthode d'authentification

**AES** : Méthode de chiffrement

**<PASSWORD\>** : Mot de passe d'authentification

**<ENCRYPTION_PASSWORD>** : Mot de passe de chiffrement

Il ne reste plus qu'à redémarrer le service

```bash
systemctl restart snmpd
systemctl enable snmpd
```

### Pour tester SNMPv2c

Commande :

`snmpwalk -v2c -c public <IP_PROMOX>`

Exemple :

`snmpwalk -v2c -c public 100.101.241.99 <IP sur le réseau VPN tailscale>`

Voici la trace wireshark entre mon ordinateur et le serveur hyp-stu-331

![Screenshot 2024-12-22 at 14 35 45](https://github.com/user-attachments/assets/05cc886f-0a90-497c-a754-905c7381544a)

On peut voir ici que le traffic n'est pas crypté et donc on peut lire toutes les informations en claires.

### Pour tester SNMPv3

Commande :

`snmpwalk -v3 -u <USERNAME> -a SHA -A <PASSWORD> -x AES -X <ENCRYPTION_PASSWORD> -l authPriv <IP_PROXMOX>`

Exemple :

`snmpwalk -v3 -u snmpadmin -l authPriv -a SHA -A {#Paddington666#} -x AES -X {#Paddington666#} 100.101.241.99`

Voici la trace wireshark entre mon ordinateur et le serveur hyp-stu-331

![Screenshot 2024-12-22 at 14 36 43](https://github.com/user-attachments/assets/13566648-ed33-4eed-9a59-7499de3f6606)

On peut voir ici que le traffic est crypté et donc on ne peut pas lire toutes les informations en claires.

## Installation des serveurs sur LibreNMS

Une fois SNMP configuré sur les deux serveurs il ne vous reste plus qu'à les rajouter dans LibreNMS.

1. Connectez-vous à l'interface web de LibreNMS.

<img width="368" alt="Screenshot 2024-12-22 at 12 42 21" src="https://github.com/user-attachments/assets/67177e7a-73ec-451b-aec8-27f08614b4d0" />

2. Allez dans `Devices → Add Device`

<img width="690" alt="Screenshot 2024-12-22 at 12 42 08" src="https://github.com/user-attachments/assets/60b71bf6-6464-45eb-9437-e0f7a745a79e" />

3. Remplissez les champs :

    - Hostname/IP : IP de votre serveur Proxmox.
    - SNMP Version : Choisissez v2c ou v3 selon votre configuration.
    - Si vous avez mis en place SNMPv3, vous devez aussi remplir les champs en fonction de ce que vous avez paramétré dans les serveurs.

        - Auth Level
        - Auth User Name
        - Auth Password
        - Auth Algorithm
        - Crypto Password
        - Crypto Algoritmh

    - Community : Entrez le mot de passe SNMP (ex. public).

4. Cliquez sur Add Device.

<img width="1399" alt="Screenshot 2024-12-22 at 12 41 34" src="https://github.com/user-attachments/assets/ba101081-2623-40f1-9430-5d857e0eb833" />

5. Une fois ajouté, vérifiez que les métriques s'affichent correctement.

Vous pouvez aussi modifier votre dashboard. Voici le notre pour le moment :

![Screenshot 2024-12-22 at 14 34 35](https://github.com/user-attachments/assets/f95f120e-6824-498e-8350-6885611a0d29)

# Synthèses des concepts liés à SNMP

## C'est quoi SNMP ?

SNMP (Simple Network Management Protocol) est un protocole qui permet aux administrateurs réseaux de pouvoir manager tous les équipements réseaux en voyant l'état des disques, l'état du réseau, l'état d'usage CPU, température, etc [1]

## OID et MIB [2]

**OID** : Object Identifiers
Ce sont des identifiants uniques qui pointent vers des objets manageables. C'est une sorte d'adresse permettant d'accéder à une données précises.

Exemple OID `1.3.6.1.4.1.2021.10.1.3.1 → Charge CPU moyenne sur 1 minute`

**MIB** : Management Information Base
C'est un peu comme le dictionnaire des OID. Il permet de traduire les OID en information compréhensible.

## Authentification et community [3]

-   Authentification (SNMPv3)

    -   **noAuthNoPriv** : Pas d’authentification, pas de chiffrement (⚠️ non sécurisé).
    -   **authNoPriv** : Authentification, mais pas de chiffrement.
    -   **authPriv** : Authentification + chiffrement (recommandé).

-   Community (SNMPv1/v2c)

    -   Une "community" est une sorte de mot de passe SNMP utilisé pour l’accès aux périphériques.
    -   Exemples courants : public (lecture seule), private (écriture).

## Les apports de SNMPv3 [3]

| Protocole | Sécurité | Chiffrement | Authentification | Performances          | Cas d'utilisation                            |
| --------- | -------- | ----------- | ---------------- | --------------------- | -------------------------------------------- |
| SNMPv1    | Faible   | ❌ Non      | ❌ Non           | Léger                 | Petits réseaux, obsolète                     |
| SNMPv2c   | Faible   | ❌ Non      | ❌ Non           | Bonne                 | Réseaux plus grands, lecture seule/sécurisée |
| SNMPv3    | Élevée   | ✅ Oui      | ✅ Oui           | Légèrement plus lourd | Réseaux sécurisés, entreprises, conformité   |

## SNMP Traps [4][5]

Un Trap SNMP est une alerte envoyée par un périphérique SNMP à un serveur de supervision (comme LibreNMS) lorsqu’un événement spécifique se produit (ex. panne d’un disque dur, surcharge CPU).

# Bibliographie

[1] Wikipédia, _"Simple Network Management Protocol"_, https://fr.wikipedia.org/wiki/Simple_Network_Management_Protocol, visité le 22/12/2024 à 14h43

[2] Paessler, _"SNMP, MIBs and OIDs – an overview"_, https://www.paessler.com/it-explained/snmp-mibs-and-oids-an-overview, visité le 22/12/2024 à 14h46

[3] Solarwinds, _"A Guide to Understanding SNMP"_, https://www.solarwinds.com/assets/solarwinds/swresources/tech-tip/a_guide_to_understanding_snmp.pdf, consulté le 22/12/2024 à 14h53

[4] Reddit, _"librenms snmp traps"_, https://www.reddit.com/r/LibreNMS/comments/gb2mpr/librenms_snmp_traps/, consulté le 22/12/2024 à 15h02

[5] LibreNMS Docs, _"SNMP Trap Handler"_ , https://docs.librenms.org/Extensions/SNMP-Trap-Handler/, consulté le 22/12/2024 à 15h10
