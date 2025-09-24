
# 📘 Guide d'installation et configuration de GNS3 sur Ubuntu

## 📋 Table des matières

1. [Installation de GNS3](#1-installation-de-gns3)
2. [Installation de Docker CE](#2-installation-de-docker-ce)
3. [Installation des consoles additionnelles](#3-Installation-des-consoles-additionnelles)
4. [Installation des appliances réseau](#4-installation-des-appliances-réseau)
5. [Configuration des images Docker](#5-configuration-des-images-docker)

---

## 1. Installation de GNS3

### 1.1 Installation de base

Pour les distributions basées sur Ubuntu 64-bit, suivez ces étapes :

```bash
# Ajouter le repository officiel GNS3
sudo add-apt-repository ppa:gns3/ppa

# Mettre à jour la liste des paquets
sudo apt update

# Installer GNS3 GUI et Server
sudo apt install gns3-gui gns3-server
```

### 1.2 Support des images Cisco IOU

Pour utiliser les images Cisco IOU (IO Unified), installez dynamips :

```bash
sudo snap install dynamips

```

---

## 2. Installation de Docker CE (aller voir en ligne)

### 2.1 Nettoyage des anciennes versions

Avant d'installer Docker CE, supprimez toute ancienne installation :

```bash
# Supprimer les anciennes versions de Docker
sudo apt remove docker docker-engine docker.io containerd runc

# Supprimer l'installation snap si présente
sudo snap remove docker
```

### 2.2 Installation des prérequis

```bash
# Installer les paquets nécessaires pour HTTPS
sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
```

### 2.3 Configuration du repository Docker

```bash
# Importer la clé GPG officielle de Docker
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

# Ajouter le repository stable de Docker
sudo add-apt-repository \
"deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(. /etc/os-release && echo $VERSION_CODENAME) stable"
```

### 2.4 Installation de Docker CE

```bash
# Mettre à jour l'index des paquets
sudo apt update

# Installer Docker CE
sudo apt install docker-ce
```

---


### 3 Installation des consoles additionnelles

Pour une meilleure expérience avec les consoles graphiques :

```bash
# Installation de TigerVNC (pour les consoles VNC)
sudo apt install tigervnc-viewer tigervnc-standalone-server tigervnc-common

# ...
```

---

## 4. Installation des appliances réseau

### 4.1 Vue d'ensemble des appliances nécessaires

Pour notre environnement de laboratoire, nous aurons besoin de :

| Type           | Appliance     | Image requise                                          | Description               |
| -------------- | ------------- | ------------------------------------------------------ | ------------------------- |
| **Routeur**    | Cisco 3725    | c3725-adventerprisek9-mz.124-15.T14.image              | Routeur classique         |
| **Routeur L3** | Cisco 3725 L3 | c3725-adventerprisek9-mz.124-15.T14.image              | Routeur avec fonctions L3 |
| **Routeur**    | Cisco IOSv    | vios-adventerprisek9-m.vmdk.SPA.156-2.T                | Routeur virtuel           |
| **Switch**     | Cisco IOSvL2  | vios_l2-adventerprisek9-m.SSA.high_iron_20180619.qcow2 | Switch L2                 |
| **Pare-feu**   | pfSense       | pfSense-CE-2.6.0-RELEASE-amd64.iso                     | Pare-feu open source      |

### 📦 4.1.1 Récupération des images depuis la VM fournie

> **Note importante** : Toutes les images nécessaires (Cisco et Docker) sont disponibles dans la VM VMware GNS3 fournie par le professeur lors du premier cours de sécurité des réseaux.

#### Localisation des images Cisco

Les images Cisco se trouvent dans la VM à l'emplacement suivant :
```
/home/[utilisateur]/GNS3/Images/
├── IOS/       # Images pour les routeurs Cisco classiques (.image)
└── QEMU/      # Images pour les appareils virtualisés (.qcow2, .vmdk)
```

#### Transfert des images vers votre machine

Depuis la VM VMware, vous pouvez transférer les images de plusieurs façons :
- **Dossier partagé VMware** : Configurer un shared folder entre la VM et l'hôte
- **Clé USB** : Monter une clé USB dans la VM et copier les fichiers
- **Réseau** : Utiliser SCP, SFTP ou un partage réseau
- **VMware Tools** : Glisser-déposer si VMware Tools est installé

Récupérez toutes les images dont vous aurez besoin depuis les dossiers `/home/[utilisateur]/GNS3/Images/IOS/` et `/home/[utilisateur]/GNS3/Images/QEMU/`.

### 4.2 Procédure d'installation d'une appliance

#### Étape 1 : Ouverture du gestionnaire de templates

<img width="320" height="1010" alt="Screenshot from 2025-09-23 14-36-53" src="https://github.com/user-attachments/assets/697ad41a-192d-441c-9ce8-ea206f15cbf6" />

1. Dans la barre latérale gauche, cliquez sur l'icône correspondant au type d'appareil

2. Cliquez sur **"+ New template"** en bas de la liste

<img width="320" height="1010" alt="image" src="https://github.com/user-attachments/assets/d373410d-9a20-4e8a-be98-278a030b2efa" />

#### Étape 2 : Sélection de l'appliance

1. Sélectionnez **"Install an appliance from the GNS3 server (recommended)"**
2. Cliquez sur **"Next >"**

<img width="936" height="668" alt="image" src="https://github.com/user-attachments/assets/9b883fc6-53b3-44d1-ad62-8dcd294a859d" />

3. Dans la barre de recherche, tapez le nom de l'appliance (ex: "Cisco 3725")
4. Sélectionnez l'appliance dans la liste
5. Cliquez sur **"Install"**

<img width="936" height="668" alt="image" src="https://github.com/user-attachments/assets/cc54e31a-bc91-4ec6-9124-5884438402ca" />

#### Étape 3 : Configuration de l'installation

1. Choisissez **"Install the appliance on your local computer"**
2. Cliquez sur **"Next >"**

<img width="936" height="668" alt="image" src="https://github.com/user-attachments/assets/6f025e79-3e34-45e1-97a7-ad8288640eae" />

3. Si demandé, laissez le binary par défaut et cliquez sur **"Next >"**
4. Passez les instructions d'installation en cliquant sur **"Next >"**

#### Étape 4 : Import des fichiers

<img width="936" height="668" alt="image" src="https://github.com/user-attachments/assets/1470dedf-8eb1-4f98-92f0-6b45cd064f04" />

1. Cliquez sur **"Browse"** pour sélectionner l'image principale
2. Si nécessaire, téléchargez la startup-config :
   - Cliquez sur le fichier de configuration
   - Cliquez sur **"Download"**
   - Le téléchargement démarrera automatiquement

<img width="936" height="668" alt="image" src="https://github.com/user-attachments/assets/222e537e-86d0-4673-bd70-c6962df68407" />

3. Une fois tous les fichiers en vert, cliquez sur l'appareil puis **"Next >"**
4. Confirmez avec **"Yes"** puis **"Finish"**

### 4.3 Configuration post-installation

#### Configuration d'un routeur Cisco 3725

1. Sélectionnez le routeur dans la barre latérale
2. Cliquez sur **"Configure template"**

<img width="936" height="668" alt="image" src="https://github.com/user-attachments/assets/ab5d3034-7c86-45a3-824c-56e3f1473441" />

**Paramètres recommandés :**

```
Onglet "General settings":
- Name: Cisco 3725
- Category: Routers
- Symbol: Choisir l'icône appropriée

Onglet "Memories and disks":
- RAM size: 256 MiB
- NVRAM size: 256 KiB
- PCMCIA disk 0: 1 MiB
- PCMCIA disk 1: 1 MiB
```

3. Cliquez sur **"Apply"** puis **"OK"**

<img width="936" height="668" alt="image" src="https://github.com/user-attachments/assets/abf8dbff-6a0f-4ae0-90c3-640a133a83ff" />
  
symbole: `:/symbols/affinity/circle/blue/router.svg`

#### Pour le `CSW C3725`
`Edit` > `Preferences` > `Dynamips` > `IOS routers` > `New` > Select the image : `c3725-adventerprisek9-mz.124-15.T14.image` > Click on `This is an EtherSwitch router` and set name to `CSW C3725` > let all by default and install
  
symbole: `:/symbols/affinity/square/blue/interconnect.svg`

#### Pour le IOSv 15.6(2)T
    
`New template` > from server > `Cisco IOSv` > `local computer` > select qemu binary > select `IOSv version 15.6(2)T, Télécharger le fichier `IOSv_startup_config.img` et import l'autre
  
Symbole: `:/symbols/affinity/circle/red/router.svg`

#### Pour le IOSvL2 15.2.1
  
`New template` > from server > `Cisco IOSvL2` > `local computer` > select qemu binary > select `IOSvL version 15.2.1`, import le fichier
  
symbole: `:/symbols/affinity/square/red/switch.svg`

---

## 5. Configuration des images Docker

### 5.1 Liste des conteneurs Docker nécessaires

| Nom            | Type de console | Utilisation                 |Image                        |Symbole                                  |
| -------------- | --------------- | --------------------------- |-----------------------------|-----------------------------------------|
| **Apache**     | Telnet          | Serveur web                 |ls/apache:latest             |:/symbols/affinity/square/gray/server.svg|
| **Juice Shop** | Telnet          | Application web vulnérable  |bkimminich/juice-shop        |:/symbols/affinity/square/gray/bug.svg   |
| **Kali Linux** | Telnet          | Tests de sécurité           |kalilinux/kali-rolling:latest|:/symbols/affinity/square/gray/scull.svg |
| **Nginx**      | Telnet          | Serveur web/proxy           |ls/nginx:latest              |:/symbols/affinity/square/gray/server.svg|
| **RED**        | VNC             | Machine attaquante avec GUI |ls/red:latest                |:/symbols/affinity/square/gray/scull.svg |
| **Ubuntu CLI** | Telnet          | Machine Linux basique       |ls/ubuntu_cl:latest          |:/symbols/affinity/square/gray/xml.svg   |
| **Ubuntu GUI** | VNC             | Desktop Ubuntu              |ls/gns3web:latest            |:/symbols/affinity/square/gray/user.svg  |

### 📦 5.1.1 Export et import des images Docker

#### Sur la VM source - Export de TOUTES les images

1. **Connexion à la VM GNS3 et export complet**
   ```bash
   # Créer un dossier pour l'export
   mkdir ~/docker-export
   cd ~/docker-export
   
   # Exporter TOUTES les images Docker présentes dans un seul fichier
   docker save -o all_images.tar $(docker images --format "table {{.Repository}}:{{.Tag}}" | grep -v REPOSITORY)
   
   # Compresser pour faciliter le transfert
   gzip all_images.tar
   ```

2. **Transfert du fichier**
   
   Transférez le fichier `all_images.tar.gz` vers votre machine locale en utilisant la méthode de votre choix (dossier partagé VMware, clé USB, réseau, etc.)

#### Sur votre machine locale - Import de toutes les images

1. **Décompression et import**
   ```bash
   # Décompresser l'archive
   gunzip all_images.tar.gz
   
   # Importer TOUTES les images d'un seul coup
   docker load -i all_images.tar
   ```

2. **Vérification**
   ```bash
   # Vérifier que toutes les images sont bien importées
   docker images
   ```

### 5.2 Procédure d'ajout d'un conteneur Docker

#### Étape 1 : Accès aux préférences

1. Menu **Edit** → **Preferences...**
2. Dans la barre latérale, cliquez sur **"Docker containers"**
3. Cliquez sur **"New"**

<img width="1000" height="739" alt="image" src="https://github.com/user-attachments/assets/6908df2a-cc18-49ea-86da-b1f3977a945c" />

#### Étape 2 : Configuration du conteneur

1. **Sélection de l'image**
   - Recherchez et sélectionnez l'image souhaitée
   - Cliquez sur **"Next >"**

<img width="1000" height="739" alt="image" src="https://github.com/user-attachments/assets/7f998c2e-b595-475e-a0bc-1481ab73b9f0" />

2. **Nom du conteneur**
   ```
   Exemples de noms :
   - Apache
   - RED
   - Ubuntu GUI
   ```
   - Entrez un nom descriptif
   - Cliquez sur **"Next >"**

<img width="1000" height="739" alt="image" src="https://github.com/user-attachments/assets/ee54835a-d2d6-417a-b48e-fa282f371058" />

3. **Configuration réseau**

   - Nombre d'adaptateurs : **1** (par défaut)
   - Cliquez sur **"Next >"**

4. **Commande de démarrage**

   - Laissez vide (sauf cas spécifique)
   - Cliquez sur **"Next >"**

5. **Type de console**

   | Si l'image est...        | Sélectionnez |
   | ------------------------ | ------------ |
   | Sans interface graphique | **telnet**   |
   | RED ou Ubuntu GUI        | **vnc**      |

   - Cliquez sur **"Next >"**

<img width="1000" height="739" alt="image" src="https://github.com/user-attachments/assets/fb816808-c386-423a-8785-08604f275127" />

6. **Variables d'environnement**
   - Généralement vide
   - Cliquez sur **"Finish"**

#### Étape 3 : Personnalisation finale

1. Double-cliquez sur le conteneur créé
2. Modifiez l'icône si souhaité
3. Ajustez les paramètres si nécessaire

<img width="1000" height="739" alt="image" src="https://github.com/user-attachments/assets/e726ca0c-4220-4137-9cc3-4c923fc6a273" />

## 📝 Notes et dépannage

### Problèmes fréquents

| Problème | Solution |
|----------|----------|
| Permission denied Docker | Déconnexion/reconnexion après ajout aux groupes |
| Console VNC ne s'ouvre pas | Installer `tigervnc-viewer` |
| Erreur de mémoire | Augmenter la RAM dans les paramètres du template |

### Ressources utiles

- 📖 [Documentation officielle GNS3](https://docs.gns3.com/)
- 💬 [Forum de la communauté](https://gns3.com/community)