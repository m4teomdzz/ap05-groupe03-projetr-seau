
# Groupe 3B (On avais pas de SLAM dans notre groupe c'est pour ça que le readme et identique au mission-réseaux.md)

# Mission Réseau — Modernisation de l'infrastructure CREATOR HUB

## 1. Objectif de la mission
Moderniser le réseau informatique des bâtiments **A** et **B** de **CREATOR HUB** (94 postes, 136 prises RJ45) afin de généraliser le débit **10 Gbit/s (10 GbE)** et de proposer des solutions de stockage **NAS** adaptées aux 5 entreprises résidentes.

---

## 2. Travaux réalisés

### Volet n°1 — Câblage interne et plan d'adressage IP (Excel)
* **Calcul des longueurs de câbles cuivre (Cat 6A blindé) :**
  * **Bâtiment A (44 prises) :** 1 122 m + 10 % de marge = **1 234,2 m**
  * **Bâtiment B (92 prises) :** 2 346 m + 10 % de marge = **2 580,6 m**
  * **Total site (136 prises) :** **3 814,8 m** (soit **8 tourets de 500 m** à commander).
* **Plan d'adressage IPv4 :** Attribution des adresses sur le réseau `172.16.0.0 / 255.255.0.0` selon la règle `172.16.[Bâtiment][Bureau].[PC]` (ex. `172.16.101.1` pour le Bât. A, Bureau 01, PC 1) avec séparation logique par **VLAN**.

### Volet n°2 — Interconnexion des bâtiments A et B
* **Comparatif technique :** Étude entre cuivre Cat 6A, fibre Multimode OM4 et fibre Monomode OS2 sur la distance extérieure de **52 m**.
* **Solution retenue :** **Fibre optique Monomode OS2 (12 brins)** sous fourreau enterré (**70 m** avec mou en baie) reliant les locaux techniques **A10** et **B10**, équipée de 2 tiroirs optiques LC Duplex et 2 transceivers **SFP+ 10GBASE-LR (10 Gbit/s)** pour garantir l'isolation électrique et l'évolutivité.

### Volet n°3 — Commutation et mise à niveau des postes (10 GbE)
* **Commutation :** Sélection de **6 switches manageables 24 ports 10GBASE-T + 4 ports SFP+** (*Netgear XS728T* : 2 en baie A10 et 4 en baie B10).
* **Mise à niveau des PC :** Sur 94 ordinateurs, 12 disposent déjà du 10 GbE. Préconisation de **82 cartes réseau PCIe x4 10GBASE-T** (*ASUS XG-C100C* : 23 pour le Bât. A et 59 pour le Bât. B) pour remplacer les interfaces 1 GbE et 2,5 GbE.

### Volet n°4 — Étude comparative et préconisation de NAS
* **Catalogue comparatif (5 modèles chiffrés) :** Dimensionnement avec marge de **+50 % à +60 %** et sécurité RAID :
  * **StreamLab (8 To → 12 To utiles) :** Synology DS423+ (4 × 4 To, RAID 5) — *1 480 € TTC*
  * **Pixel Studio (12 To → 18 To utiles) :** QNAP TS-464 (4 × 6 To, RAID 5 + cache NVMe) — *2 290 € TTC*
  * **Graphik Studio (16 To → 24 To utiles) :** Synology DS923+ (4 × 8 To, RAID 5 + 10 GbE) — *2 420 € TTC*
  * **Motion Factory (40 To → 64 To utiles) :** QNAP TVS-h674 (6 × 16 To, RAID 6 + NVMe + 10 GbE) — *8 160 € TTC*
  * **Horizon Films (60 To → 96 To utiles) :** Synology DS1821+ (8 × 16 To, RAID 6 + NVMe + 10 GbE) — *7 770 € TTC*
* **Fiche de préconisation distincte :** Rédaction de l'étude détaillée pour **Motion Factory** (montage vidéo 4K collaboratif).

### Livrables produits
* `calculs-cablage.xlsx` : Feuilles de calcul des longueurs de câbles et plan d'adressage IP.
* `documentation-technique.pdf` : Synthèse des choix techniques réseau et stockage.
* `devis-creator-hub.pdf` : Devis chiffré conforme DGCCRF incluant matériel réseau, 5 NAS et main-d'œuvre (**51 441,33 € HT** / **61 729,60 € TTC**).
* `preconisation-nas-motion-factory.pdf` : Fiche de recommandation NAS dédiée à Motion Factory.

---

## 3. Répartition individuelle du travail (Équipe)
* **[Emilien — Membre 1] :** Complétion du fichier Excel (calculs de longueurs de câbles, plan d'adressage IP), étude de l'interconnexion fibre optique (Volet 2) et recensement des cartes réseau 10 GbE (Volet 3).
* **[Mateo — Membre 2] :** Réalisation du catalogue comparatif des 5 NAS (Volet 4), rédaction de la fiche de préconisation pour Motion Factory, montage du devis chiffré (mentions DGCCRF) et mise en forme de la documentation technique.