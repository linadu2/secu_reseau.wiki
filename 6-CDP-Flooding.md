* **Objectif :** 

Démontrer une attaque par Déni de Service (DoS) en saturant la table de voisins CDP d'un switch.

* **Attaque :** 

La machine `RED-01` utilise l'outil `yersinia` pour envoyer des milliers de faux paquets CDP au switch `SW-01`.

* **Vulnérabilité :** 

Le protocole CDP est activé par défaut sur tous les ports d'un switch Cisco. Il n'y a pas de limitation au nombre de voisins qu'un port peut apprendre.

* **Déroulement de l'attaque :**

    1.  **Situation normale :** La commande `show cdp neighbors` sur `SW-01` affiche un seul voisin légitime (`RT-01`).
    2.  **Lancement de l'attaque :** `yersinia -G`(interface graphique) est lancé sur `RED-01` avec l'option "flooding CDP table".
    3.  **Impact observé :**
        * La sortie de `show cdp neighbors` est inondée de milliers de faux voisins.
        * La commande `show processes cpu history` montre une utilisation du CPU proche de 100%, rendant le switch lent et instable.

* **Configuration de la protection :** 

La solution est de désactiver CDP sur les ports où il n'est pas nécessaire, c'est-à-dire les ports d'accès pour les utilisateurs finaux.

`(Sur SW-01) : 
- int g0/2
no cdp enable`


* **Résultat :** 

Le switch ignore les paquets CDP venant du port de l'attaquant, neutralisant complètement l'attaque.