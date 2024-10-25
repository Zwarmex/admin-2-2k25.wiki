# Informations globales

<details>
<summary>RESEAU HYP 331</summary>

Interfaces | MAC add | nom linux (cli) | bridge linux
-- | -- | -- | --
net0 | BC:24:11:2E:0C:C5 | enp6s18 | mgmt
net1 | BC:24:11:A4:10:C5 | enp6s19 | mig
net2 | BC:24:11:8E:D7:A1 | enp6s20 | san
net3 | BC:24:11:E4:32:A4 | enp6s21 | lan
</details>

<details>
<summary>RESEAU HYP 332</summary>

Interfaces | MAC add | nom linux (cli) | bridge linux
-- | -- | -- | --
net0 | BC:24:11:D3:08:98 | enp6s18 | mgmt
net1 | BC:24:11:D9:63:E2 | enp6s19 | mig
net2 | BC:24:11:69:69:D2 | enp6s20 | san
net3 | BC:24:11:90:8E:DF | enp6s21 | lan

</details>

# Avant de commencer...

Nous allons créer 3 nouveaux linux bridge sur chacun de nos proxmox : 

1. san
- Donnez-lui l’IP 10.250.HYPID.GID et 10.250.HYPID.2GID
- Liez-le avec l’interface physique connectée au réseau ‘san’
- Mettez le MTU à 9000
<img width="664" alt="image" src="https://github.com/user-attachments/assets/059bb237-fc89-4dae-be7e-a7a761c2d66f">

2. migration
- Donnez-lui l’IP 10.250.GID.GID et 10.250.GID.2GID
- Liez-le avec l’interface physique connectée au réseau ‘mig’
<img width="670" alt="image" src="https://github.com/user-attachments/assets/a343d6e7-92b9-4ab9-921f-7a68f4f2d25e">

3. lan
- Ne lui donner pas d'IP
- Activer les vlans
- Liez-le avec l’interface physique connectée au réseau ‘lan’
<img width="671" alt="image" src="https://github.com/user-attachments/assets/ef5d52d8-255b-415a-8959-b65f71072226">

_HYPID est le numéro de l’hyperviseur physique sur lequel se trouve votre hyperviseur virtuel (1 pour les groupes 1X, 2 pour les groupes 2X, …)_

_Pour rappel vous pouvez trouver cette information sur hyp01.lssystem.be (en comparant la MAC)_

Vous devriez donc voir ceci : 
![image](https://github.com/user-attachments/assets/1911d738-7011-43b9-989c-37b29228f348)

# Création du cluster

Dans le premier hyperviseur (celui qui contient déjà des VMs), créez un cluster :
`Datacenter > Cluster > Create Cluster`

<img width="661" alt="image" src="https://github.com/user-attachments/assets/106b5ac7-7258-4600-84b1-52c621da3697">

o Nommez le `cluster-GID`

o Choisissez le bridge migration pour le cluster network

• Récupérez les informations pour joindre le cluster `Datacenter > Cluster > Join Information`

• Utilisez ces informations pour rejoindre le cluster depuis le second hyperviseur `Datacenter > Cluster > Join Cluster`

• Configurez le cluster pour utiliser le réseau migration lorsqu’il migre des machines `Datacenter > Options > Migration Settings`

<img width="697" alt="image" src="https://github.com/user-attachments/assets/67f636bf-cd79-4628-ab2b-3c70b5119cbf">

Vous devriez voir alors ceci : 
![image](https://github.com/user-attachments/assets/c079969d-757d-473f-891e-5e2e3840ef75)

# Configuration du SAN

• Créez un nouvel espace de stockage iSCSI `Datacenter > Storage > Add > iSCSI`

<img width="355" alt="image" src="https://github.com/user-attachments/assets/be5e4c96-1f15-4436-b4f6-76aa1ea298d2">

o Le portail est 10.250.HYPID.1

o Vérifiez que Nodes est bien mis à All (No restrictions)

o !Choisissez la target correspondant à votre groupe !

<img width="463" alt="image" src="https://github.com/user-attachments/assets/3a8756d5-0240-45db-959b-cf43cb3b2b82">

• Créez un nouveau LVM au niveau du datacenter `Datacenter > Storage > Add > LVM`

o Choisissez votre disque iSCSI comme stockage de base

o Choisissez votre le volume de base portant le numéro de votre groupe

o Cochez ‘Shared’

o Vérifiez que Nodes est bien mis à All (No restrictions)

<img width="496" alt="image" src="https://github.com/user-attachments/assets/e7e7ad24-cc50-4ca7-8d44-997f7a2a5d28">

# Finition

Maintenant que tout est prêt, nous allons migrer une de nos VMs sur le deuxieme hyperviseur.
Pour celà, `Clic droit > Migrer`
On va maintenant essayer de ping les vms entre elles et voir si elles ont toujours accès à internet.

Ping depuis deb1 : 

![image](https://github.com/user-attachments/assets/9fa38b07-9350-4ed4-b4d1-5563f7c0c144)

Ping depuis deb2 : 

![image](https://github.com/user-attachments/assets/80876aaa-de66-43b0-b56f-0e349dbc0d69)


+++ Nous avons eu un problème lorsque nous avons voulu créer notre storage VMs car le premier storage était nommé pareil. Nous vons donc supprimé le stockage existant, nous avons donc recréer les VMs depuis l'hyperviseur 1 pour ensuite migrer deb2 vers le deuxième hyperviseur.
Voici donc notre nouvelle configuration : 

- deb1 
  - Carte réseau 1
    - Réseau : lan
    - IP : 192.168.1.1
  - Carte réseau 2
    - Réseau : vmbr0
    - Ip : 172.16.0.133
    - Gateway : 172.16.0.1

Nous avons donc mis les nameserver sur les deux vms et nous avons configurer la NAT sur deb1 (en activant par la même occasion `net.ipv4.ip_forward=1')



