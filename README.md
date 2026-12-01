# Voiture autonome DonkeyCar : une conduite par vision qui généralise à des circuits inconnus

**Objectif :** conduire sur n'importe quel circuit du simulateur DonkeyCar, y compris ceux que le modèle n'a jamais vus.

## Le problème
Un modèle entraîné sur les images d'un seul circuit apprend ce circuit, pas la conduite : c'est du surapprentissage. Dès que la couleur des lignes, le sol ou l'éclairage changent, il se trompe.

## L'approche
1. **Données 100 % générées :** 200 000 routes synthétiques, vues à travers la caméra calibrée du simulateur. Bordures de toutes les couleurs (ou sans ligne), sols variés, ombres, murs, marquages parasites. Dans 18 % des images, la voiture est hors de la route, pour apprendre à revenir.
2. **Prétraitement :** chaque image devient une carte des bordures (2 × 32 × 80), identique à l'entraînement et en conduite.
3. **Modèle BorderNet (CNN, PyTorch) :** il prédit la courbure de la route à venir, la position latérale, l'orientation de la voiture et la largeur de voie.
4. **Contrôle :** l'angle de braquage combine l'anticipation de la courbure et une correction de la position et de l'orientation. La vitesse est réduite avant les virages.

## Résultats
- Le modèle n'a jamais vu de vraie image pendant l'entraînement.
- **Conduite sans erreur sur 9 des 10 circuits du simulateur**, dont aucun n'a servi à l'entraînement.
- Sur 6 000 images réelles jamais vues : **89 % de virages correctement identifiés** (gauche / tout droit / droite), **sans aucune confusion entre gauche et droite**.

## Outils
Python, PyTorch, Kaggle (GPU), simulateur gym-donkeycar

## Fichiers principaux
- `synth_borders_v2.py` : générateur de routes synthétiques
- `border_map.py` : prétraitement de l'image
- `train_borders_v2_kaggle.ipynb` : entraînement et test sur images réelles
- `drive_roadnet_v9.py` : conduite dans le simulateur
