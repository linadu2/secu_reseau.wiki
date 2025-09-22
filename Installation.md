Première chose, vous devez obtenir de manière légale une ISO d'un router cisco c3725

  ---  
Voici la liste des appliances:
 - Docker Apache
 - Cisco c3725
 - Cisco IOSv 15.6(2)T
 - Cisco IOSvL2 15.2.1
 - CSW c3725
 - Docker juice-shop
 - Docker Kali
 - Docker nginx
 - pfSense 2.7.2
 - Docker RED
 - Docker Ubuntu CLI
 - Docker Ubuntu GUI

  ---  

# Installation des Docker
Premièrement il vous faudr installer `Docker engine` sur vore ordi  
Égalment TigerVNC, sur Debian et dérivé: `sudo apt install tigervnc-standalone-server tigervnc-common tigervnc-viewer`

Pour load les images docker: `docker load -i <filename.tar>`  
  
Ensuite aller dans `Edit` > `Preferences` > `Docker containers` > `New` > `Run this docker container on my local computer` > Choisir l'image  
Tout par défaut sauf la console pour les Docker avec GUI (`Ubuntu GUI` et `RED`) choisir `vnc` sinon `telnet`  
  
Suivre cette procédure pour toutes ces images:
 - `ls/apache:latest`
 - `bkimminich/juice-shop`
 - `kalilinux/kali-rolling:latest`
 - `ls/nginx:latest`
 - `ls/red:latest`
 - `ls/ubuntu_cl:latest`
 - `ls/gns3web:latest`

# Installation de pfSense
Télécharger l'ISO de pfSense 2.7.2 (`pfSense-CE-2.7.2-RELEASE-amd64.iso`)  
Télécharger le fichier `pfsense.gns3a` et `empty100G.qcow2` depuis le marketplace de GNS3 (Faire attention a la version !!)
  
`New Template` > `import an appliance file` > séléctionner pfsense.gns3a > `install on my local computer` >  importer l'ISO, séléctionner `ready to install`

