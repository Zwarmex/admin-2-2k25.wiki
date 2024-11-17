## Prérequis

L'iso du windows serveur : [cliquer ici](https://go.microsoft.com/fwlink/p/?LinkID=2195280&clcid=0x409&culture=en-us&country=US)

Si ce lien ne fonctionne plus, rendez-vous sur [ici](https://info.microsoft.com/ww-landing-windows-server-2022.html) et complètez le formulaire

L'iso pour les VirtIO : [cliquer ici](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso)

## Installation Windows

Nous allons commencer par créer notre machine qui nous servira de domain controller.

![Screenshot 2024-11-04 at 19 53 01](https://github.com/user-attachments/assets/02ea4ca8-70ad-4320-bfcb-80ff82d57da7)

On lui donne un nom, ici `AD-DC`

![Screenshot 2024-11-04 at 19 53 05](https://github.com/user-attachments/assets/eb1c2930-ab0f-46c2-aa7e-203aec898347)

On va ensuite lui donner l'iso windows server téléchargé au préalable.
On va aussi cliquer sur 'Add additionnal drive VirtIO drivers afin que nous puissions utiliser du matériel virtuel sur notre serveur comme par exemple les disques durs, adaptateurs réseaux, etc. Pour l'iso nous allons renseigné celui-ci que nous avons téléchargé au préalable.

![Screenshot 2024-11-04 at 19 53 11](https://github.com/user-attachments/assets/384b9b3a-1a1f-4385-a9f5-4513741e9b59)

![Screenshot 2024-11-04 at 19 53 16](https://github.com/user-attachments/assets/ff02be73-39c8-4cdb-81f0-6d509e498119)

Nous allons attribuer 40Gb à notre VM.

![Screenshot 2024-11-04 at 19 53 21](https://github.com/user-attachments/assets/68348b90-1e3f-4f5f-a1e6-f56760893419)

Nous allons attribuer 4 coeurs à notre VM.

![Screenshot 2024-11-04 at 19 53 26](https://github.com/user-attachments/assets/c4043c40-fdae-4b32-bb8c-1fc935cf3e78)

Nous allons attribuer 4Gb de RAM.

![Screenshot 2024-11-04 at 19 53 31](https://github.com/user-attachments/assets/1140307f-8e41-4588-9842-b6b96007fc4f)

Pour le réseau, nous allons connecter l'adaptateur réseau au réseau lan.
Et ensuite, vous pouvez mettre votre VM dans le vlan que vous souhaitez en mettant le nombre correspondant dans "vlan tag".

<img width="846" alt="Screenshot 2024-11-05 at 11 50 17" src="https://github.com/user-attachments/assets/e144e07b-6db9-499e-865a-ab4f7cb959dd">

On va maintenant pouvoir boot notre VM. Au moment de choisir le disque dur, vous verrez qu'il n'y a rien. Vous devez donc cliquer sur `load drivers`. Vous allez ensuite sélectionner l'avant dernier `D:\amd64\w10\vioscsi.inf`.

Nous allons configurer notre pfsense afin d'avoir accès à internet, de créer et gérer les vlans, etc.
Pour suivre la configuration, ça se passe [ici](https://github.com/Zwarmex/admin-2-2k25/wiki/PFSense).

Si vous avez des problèmes réseau, que votr epc ne trouve pas l'adaptateur réseau, vous devez allez installer les drivers VirtIO. Pour ce faire, vous allez vous rendre dans l'explorateur de fichier puis sur le cd VirtIO et vous allez tout en bas et vous double-cliquez sur virt-win-gt-{votre architecture (x64 ou x86)}. Vous allez maintenant pouvoir voir votre adaptateurs réseaux.

Vous allez recommencer depuis le début pour créer une deuxieme machine qui nous servira de client.

## Configuration du domaine

### Changement du nom

<img width="1680" alt="Screenshot 2024-11-05 at 11 59 35" src="https://github.com/user-attachments/assets/6da368dd-e8eb-4089-8dd8-6e3bb3420a2f">

On va aussi aller changer le nom de notre pc. Pour ça, `Settings > System > Info > Rename this pc`

### Changement du fuseau horaire

Pour cela nous allons nous rendre dans `Settings > Time & Language > Date & Time > Time zone` et mettre le bon fuseau horaire.

### Configuration d'un adresse IP statique

Nous allons faire un clic droit sur l'adaptateur réseau et cliquer sur `Open Network & Internet Settings > Change adapter options > Clic droit Ethernet > Properties > Double clic TCP/IPv4`. ET vous renseigner une adresse ip qui se trouve dans votre réseau lan.

### Configuration des roles & features

Nous allons maintenant configurer notre serveur afin qu'il tienne plusieurs rôles :

-   Active Directory Domain Service
-   DNS
-   DHCP
-   File Sharing

Nous allons donc nous rendre dans `Server Manager > Manage > Add Roles & Features`.

![Screenshot 2024-11-12 at 21 18 48](https://github.com/user-attachments/assets/d6f8576d-cd3c-41b5-9e8e-8cdf4f56c49c)

Nous allons choisir notre serveur dans la liste.

![Screenshot 2024-11-12 at 21 18 53](https://github.com/user-attachments/assets/775188d7-1901-472c-8b12-bf5298559796)

Et nous allons cochez les choses qui se rapportent au rôles exprimés plus haut.

![Screenshot 2024-11-12 at 21 19 57](https://github.com/user-attachments/assets/a51f3358-f6ea-41aa-8f97-da8249548356)

Nous allons maintenant promouvoir notre serveur en tant que Domain Controller en choisissant comme nom de domaine `group33.lab`.

![Screenshot 2024-11-12 at 21 33 47](https://github.com/user-attachments/assets/40b75e89-550b-43e8-b662-181e094a88e2)

Nous allons configurer un mot de passe de restauration

![Screenshot 2024-11-12 at 21 34 24](https://github.com/user-attachments/assets/0b019c83-a3c8-4dec-be08-419dbadcecdb)

![Screenshot 2024-11-12 at 21 35 56](https://github.com/user-attachments/assets/cb56cf1f-a0d2-44e4-ad00-1c0ba0df7a12)

Ensuite le serveur va redémarrer

![Screenshot 2024-11-12 at 21 39 11](https://github.com/user-attachments/assets/5b27767c-429a-472e-b719-91d910d83f01)

Et lorsqu'il aura redémarré, vous devriez voir le nom NetBIOS que vous lui avez donné plus haut.

Vérifier l'installation avec Vérifiez l’installation avec les commandes `dcdiag` et `dcdiag /test:DNS` dans l’invite
de commandes.

![Screenshot 2024-11-12 at 21 49 59](https://github.com/user-attachments/assets/01f38ac3-d059-47ff-a849-fd75eb09134e)

`dcdiag`

![Screenshot 2024-11-12 at 21 50 52](https://github.com/user-attachments/assets/4efc713f-3587-4ee4-aaf5-55ef053d54c6)

`dcdiag /test:DNS`

## Gestion de l’AD avec la console ADUC

## Création OU

On va créer maintenant les différentes OU :

-   utilisateurs
-   ordinateurs
-   groupes

Pour cela il faut faire cliquer sur votre nom de domaine ici `group33.lab` puis sur l'icone de dossier avec l'astérisque orange. Il faut répéter l'étape autant de fois que l'on veut des OU.

![Screenshot 2024-11-12 at 21 44 34](https://github.com/user-attachments/assets/07a0a316-adc5-4b00-b2bb-63a317693d03)

On va maintenant créer des users. Pour ça, cliquer sur le dossier utilisateur puis sur l'icone de la personne avec l'astérisque orange. Puis compléter les informations demandées.

![Screenshot 2024-11-12 at 21 45 34](https://github.com/user-attachments/assets/4344844c-09f7-4ba8-a629-eae758aa4556)

![Screenshot 2024-11-12 at 21 45 51](https://github.com/user-attachments/assets/e58996a6-a652-4761-a421-7e9c4bb2c6ba)

On va ajouter nos users dans le groupe étudiants.

![Screenshot 2024-11-12 at 21 46 37](https://github.com/user-attachments/assets/c637b6b2-2e49-4a1b-a680-93b12064a0fb)

`groupes > clic droit etudiants > properties > members > add` là vous ajoutez vos users et vous cliquez sur Apply.

## Join client to domain

Afin de rejoindre le domaine, nous allons nous rendre sur le deuxieme pc qui fait office de client.

![Screenshot 2024-11-12 at 21 55 35](https://github.com/user-attachments/assets/d7eb4979-80a3-419e-af33-69a27d331956)

Vous allez vous rendre dans les paramètres, system, info

![Screenshot 2024-11-12 at 21 55 50](https://github.com/user-attachments/assets/3c5e7d6a-55ff-48d1-bbb8-fd1ca48b7fe2)

Vous allez ensuite cliquer sur `Rename this PC (advanced)` qui se trouve sur la droite puis vous allez cliquer sur change.

![Screenshot 2024-11-12 at 21 55 58](https://github.com/user-attachments/assets/27dfbfcc-722c-42ab-aec0-90e4de6baade)

Vous allez donc lui donner un nom cohérent (AD-Client) pour la démo.

![Screenshot 2024-11-12 at 21 57 04](https://github.com/user-attachments/assets/677dc1d1-165a-4810-8a32-2d6ccdef22dd)

Vous allez ensuite cliquer sur Domain et rentrer votr enom de domaine.
Le pc va ensuite redémarrer et vous allez pouvoir vous connecter avec le nom d'utilisateur et le mot de passe que vous avez créé.

![Screenshot 2024-11-13 at 12 03 39](https://github.com/user-attachments/assets/d14f8cbf-1414-4baa-85f3-14cf85ca2a40)

![Screenshot 2024-11-13 at 13 08 30](https://github.com/user-attachments/assets/ffe1a82a-947d-4399-83d6-430c9df925ea)

![Screenshot 2024-11-13 at 13 09 17](https://github.com/user-attachments/assets/996ac7de-db11-4f1c-bbd4-283899ef53e9)

## Gestion de domaine

A l’aide des GPO, mettez en place une stratégie unifiée pour

-   les paramètres NTP,
-   une politique de complexité de mots de passe,
-   autoriser la connexion RDP pour tous les membres du groupe “etudiants”.

![Screenshot 2024-11-13 at 13 52 14](https://github.com/user-attachments/assets/44dde080-117f-4603-bb79-aace104da3d0)

Vous allez vous rendre dans `Edit group policy`.

### NTP Policy

Ensuite vous allez faire un clique droit sur 'Group Policy Objects' sous votre nom de domaine et vous allez donner un nom à votre GPO. Ensuite vous allez cliquer droit puis 'Edit'.

![Screenshot 2024-11-13 at 13 52 21](https://github.com/user-attachments/assets/f8d087ae-6e12-4580-b9f5-ab968cc6ba13)

![Screenshot 2024-11-13 at 13 53 40](https://github.com/user-attachments/assets/2f4839b8-08ae-45a8-8fa9-8a4b1cd7a02b)

Puis vous allez vous rendre sous `Computer Configuration > Policies > Administrative Templates > System > Windows Time Service > Time Providers`

![Screenshot 2024-11-13 at 13 54 09](https://github.com/user-attachments/assets/13314dad-38c0-4f44-afd4-97f44bbe9c24)

Vous allez ensuite Enable le GPO

### Password Complexity Policy

Ensuite vous allez faire un clique droit sur 'Group Policy Objects' sous votre nom de domaine et vous allez donner un nom à votre GPO. Ensuite vous allez cliquer droit puis 'Edit'.

Vous allez ensuite vous rendre sous `Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy`

![Screenshot 2024-11-13 at 13 57 51](https://github.com/user-attachments/assets/4493328b-48e6-4a4a-a351-49735b07fa44)

### Allow RDP group etudiants

Ensuite vous allez faire un clique droit sur 'Group Policy Objects' sous votre nom de domaine et vous allez donner un nom à votre GPO. Ensuite vous allez cliquer droit puis 'Edit'.

Vous allez ensuite vous rendre sous `Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > User Rights Assignment`

![Screenshot 2024-11-13 at 13 58 45](https://github.com/user-attachments/assets/331e04cd-569b-485c-ab65-deaa24d52020)

Double cliquer sur `Allow log on through Remote Desktop Services` et ajouter le groupe etudiants.

![Screenshot 2024-11-13 at 14 16 19](https://github.com/user-attachments/assets/62de47f9-920d-47e2-98e0-4e748bec71f8)

Pour activer le RDP sur un pc vous allez sous `Computer Configuration > Policies > Administrative Templates > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Connections` et vous activez `Allow users to connect remotely using Remote Desktop Services`

Vous devriez avoir quelque chose qui ressemble plus ou moins à ceci :

![Screenshot 2024-11-13 at 14 19 36](https://github.com/user-attachments/assets/8acf3645-f094-42f9-88ce-7d5efd0b995c)

Maintenant afin que les GPO se mettent à jour vous allez vous rendre sur votre poste client et envoyer dans l'invite de commande `gpupdate /force`

## DHCP POOL

Pour créer un pool DHCP, vous devez vous rendre dans la console DHCP. Puis vous cliquez sur IPv4, puis la petite icone avec l'écran, des barres et du vert dans l'action menu comme sur la première photo. Puis vous compléter la suite du setup wizzard comme sur les photos en dessous. 

<img width="974" alt="Screenshot 2024-11-17 at 11 27 51" src="https://github.com/user-attachments/assets/594e6e2a-ae59-47db-9ff9-e177898493b8">
<img width="968" alt="Screenshot 2024-11-17 at 11 27 58" src="https://github.com/user-attachments/assets/c778d1b5-0659-47ab-be94-ca82cd2aa2f8">
<img width="964" alt="Screenshot 2024-11-17 at 11 28 04" src="https://github.com/user-attachments/assets/1d8f6231-23d5-4adf-bf23-ea4b22448d4f">
<img width="965" alt="Screenshot 2024-11-17 at 11 28 14" src="https://github.com/user-attachments/assets/4d24eb65-ea5b-47d0-99be-f2f53ca5b4a7">
<img width="965" alt="Screenshot 2024-11-17 at 11 28 22" src="https://github.com/user-attachments/assets/62953df1-1b61-4ebe-b318-8979f9d38c4c">
<img width="968" alt="Screenshot 2024-11-17 at 11 28 29" src="https://github.com/user-attachments/assets/8545d05a-a8d1-4e4f-affc-d983c97679c6">
<img width="969" alt="Screenshot 2024-11-17 at 11 28 36" src="https://github.com/user-attachments/assets/623cf308-8e7a-4e27-8ae9-a3f19a456d9e">
<img width="971" alt="Screenshot 2024-11-17 at 11 28 51" src="https://github.com/user-attachments/assets/9ed8b5a1-1c47-4653-88e4-5ef4e96f3668">

### Vérification à l'aide de debian

Pour vérifier, nous allons essayer d'obtenir une ip via DHCP sur une machine debian basique.

1) Ajouter la vm dans le bon tag vlan (331)

<img width="1410" alt="Screenshot 2024-11-17 at 11 52 37" src="https://github.com/user-attachments/assets/5b3c76e0-c604-43e3-bccc-7f3354db9efb">

2) Mettre sa configuration d'interface en dhcp `/etc/network/interface`

<img width="826" alt="Screenshot 2024-11-17 at 11 51 57" src="https://github.com/user-attachments/assets/99a6ff7d-edff-47a9-a60e-504fe95a7c8c">

3) Configurer le dhcp relay car l'AD DC et le pool vlan 331 ne sont pas dans le même vlan `Service > DHCP relay`

<img width="1173" alt="Screenshot 2024-11-17 at 11 52 20" src="https://github.com/user-attachments/assets/578e184b-defa-40cc-a8a9-ef541e9e3d0c">

4) Demander une adresse ip soit en faisant 

```bash
dhclient -r
dhclient
```

Soit en faisant `dhclient -v eth0` -v pour verbose et eth0 par votre interface réseau

<img width="969" alt="Screenshot 2024-11-17 at 11 51 37" src="https://github.com/user-attachments/assets/222bce9d-638f-46e4-9d4d-2900bcc33e60">



## Questions

Questions

1. A quoi correspond l’acronyme “fsmo” dans le cadre de ce cours ? Expliquez brièvement le concept associé. [1]

**FSMO** (Flexible Single Master Operation) désigne des rôles spéciaux dans Active Directory, répartis en cinq rôles pour éviter les conflits de données. Ces rôles sont :

**Forêt** : _Schema Master, Domain Naming Master_
**Domaine** : _RID Master, PDC Emulator, Infrastructure Master_

2. Qu’est-ce qu’une GPO? A quoi ça sert? [2]

Une **GPO** (Group Policy Object) est un ensemble de configurations permettant de gérer et de contrôler les environnements utilisateurs et ordinateurs. Elles permettent, par exemple, de définir des politiques de sécurité, de configurer des paramètres système et de déployer des logiciels.

3. Dans les User Groups, quelle est la différence entre un Security Group et un Distribution Group? Quels sont les scopes possible d’un Security Group et à quoi correspond chaque scope? [3]

-   **Security Group** : Utilisé pour gérer les accès aux ressources réseau.
-   **Distribution Group** : Utilisé pour créer des listes de diffusion par e-mail (ne gère pas les accès).

Scopes des Security Groups :

-   **Domain Local** : Permissions pour les ressources locales au domaine.
-   **Global** : Regroupe des utilisateurs d’un domaine, pour permissions au sein de la forêt.
-   **Universal** : Peut inclure utilisateurs/groupes de toute la forêt, utilisé dans les environnements multi-domaines.

## Bibliographie :

-   [1] "Active Directory FSMO roles in Windows", 2 rédacteurs, 02/19/2024, https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/fsmo-roles, consulté le 13 novembre 2024 à 15h06

-   [2] "Group Policy Objects", X, 05/31/2018, https://learn.microsoft.com/en-us/previous-versions/windows/desktop/policy/group-policy-objects, consulté le 13 novembre 2024 à 15h20

-   [3] "Active Directory security groups", 8 rédacteurs, 09/08/2023 https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups, consulté le 13 novembre 2024 à 15h39
