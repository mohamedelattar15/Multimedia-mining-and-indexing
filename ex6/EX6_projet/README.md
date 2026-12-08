# EX6 — Segmentation d'images texturées par ligne de partage des eaux (LPE) et filtres de Gabor

## 1. Énoncé

La segmentation d'images texturées par la **ligne de partage des eaux (LPE)** ne s'applique pas directement sur l'image brute : une texture présente des variations d'intensité locales qui créent une **sur-segmentation**. Il faut transformer l'information de texture en une **image de relief** sur laquelle la LPE peut opérer.

**Travail demandé :** proposer une méthode de segmentation d'images texturées utilisant une **banque de filtres de Gabor** pour créer l'image de relief, telle que :

- les **frontières** entre textures différentes apparaissent comme des **crêtes** (valeurs élevées) ;
- les **zones de texture homogène** apparaissent comme des **vallées** (valeurs basses).

## 2. Contenu du projet

```
EX6/
├── EX6_segmentation_texture_gabor_LPE.ipynb   # solution (notebook exécuté)
├── README.md
├── images/
│   ├── im1.jpg   # mosaïque de 6 textures (2 x 3)
│   ├── im2.jpg   # 3 régions : 2 textures diagonales + disque quadrillé
│   ├── im3.jpg   # 3 régions : texture gauche, texture droite, étoile centrale
│   └── im4.jpg   # 4 régions
└── results/      # figures générées par le notebook
```

### Installation et exécution

```bash
pip install numpy opencv-python scikit-image scikit-learn scipy matplotlib jupyter
jupyter notebook EX6_segmentation_texture_gabor_LPE.ipynb
```

Exécuter ensuite toutes les cellules (*Run All*). Les figures sont aussi enregistrées dans `results/`.

## 3. Méthode proposée

```
Image ─► Prétraitement ─► Banque de Gabor (16 filtres) ─► Énergie |G*I|² ─► Lissage gaussien
      ─► Normalisation (+ ACP) ─► Gradient multi-canal = RELIEF ─► Marqueurs ─► LPE ─► Frontières
```

### Étape 1 — Prétraitement
- Chargement en niveaux de gris, conversion en `float32` dans [0, 1].
- Normalisation (moyenne nulle, écart-type 1) pour rendre l'analyse indépendante de la luminosité globale.

### Étape 2 — Banque de filtres de Gabor
Noyau **complexe** :

$$G(x,y)=\exp\!\Big(-\frac{x'^2+\gamma^2y'^2}{2\sigma^2}\Big)\exp(i\,2\pi f x'),\quad x'=x\cos\theta+y\sin\theta,\; y'=-x\sin\theta+y\cos\theta$$

| Paramètre | Valeurs |
|---|---|
| Orientations θ | 0°, 45°, 90°, 135° |
| Fréquences f (cycles/pixel) | 0,05 — 0,1 — 0,2 — 0,3 (longueur d'onde λ = 1/f = 20, 10, 5, 3,3 px) |
| σ de l'enveloppe | 4, 4, 3, 2 (respectivement pour chaque fréquence) |
| γ (excentricité) | 0,5 |
| **Nombre de filtres** | **4 × 4 = 16** |

Remarques :
- La taille du noyau est environ 6σ + 1 pour ne pas tronquer l'enveloppe.
- La composante continue (DC) de la partie réelle est retirée : le filtre ne répond pas à une simple variation de luminosité.
- OpenCV (`cv2.getGaborKernel`) travaille avec la **longueur d'onde λ** (et non la fréquence) et un noyau **réel** ; le notebook construit directement le noyau complexe (parties paire et impaire).

### Étape 3 — Énergie de réponse

$$E_i(x,y)=|G_i * I|^2=(G_i^{\text{re}}*I)^2+(G_i^{\text{im}}*I)^2$$

Le module est indépendant de la phase locale de la texture. On applique ensuite `log(1+E)` pour réduire la dynamique entre filtres.

### Étape 4 — Lissage et représentation texturale
1. **Lissage gaussien de chaque carte d'énergie** (σ_lissage = σ du filtre). C'est l'étape clé : sans lissage, l'énergie oscille *à l'intérieur* d'une texture et le gradient fabrique de fausses crêtes (sur-segmentation).
2. **Normalisation** de chaque carte (moyenne 0, écart-type 1) pour qu'aucun filtre ne domine.
3. **ACP** (5 composantes) : décorrèle les 16 cartes, réduit le bruit et le coût de calcul.

On obtient en chaque pixel un vecteur de caractéristiques décrivant sa texture.

### Étape 5 — Image de relief

$$R(x,y)=\sqrt{\sum_i\Big(\frac{\partial E_i}{\partial x}\Big)^2+\Big(\frac{\partial E_i}{\partial y}\Big)^2}$$

calculé avec des filtres de Sobel sur chaque composante, puis lissé légèrement (σ = 2) et normalisé dans [0, 1].

- Valeurs **faibles** : texture homogène (vallées) ;
- Valeurs **élevées** : transitions entre textures (crêtes).

### Étape 6 — Marqueurs et LPE
La LPE crée un bassin par minimum local ; sans contrôle, elle sur-segmente encore. On impose donc des **marqueurs** :

- **Méthode A (principale) — K-means** : classification des vecteurs de texture en *k* classes (*k* = nombre de textures), filtre médian sur la carte de classes, **érosion** de chaque classe pour n'en garder que le cœur. Toutes les composantes d'une même classe partagent la même étiquette (un marqueur = une texture).
- **Méthode B — h-minima** : marqueurs = minima du relief de profondeur ≥ *h* (`skimage.morphology.h_minima`). Ne nécessite pas *k*, mais *h* est à régler.

Puis `skimage.segmentation.watershed(relief, markers)`.

### Étape 7 — Visualisation
Pour chaque image : image originale, réponses de Gabor, image de relief, marqueurs, segmentation LPE, frontières superposées (`mark_boundaries`).

## 4. Images de test

| Image | Régions attendues | Difficultés |
|---|---|---|
| `im1` | 6 (mosaïque) | Séparateurs blancs entre textures, textures fines (tissu) peu contrastées |
| `im2` | 3 | Frontière courbe (disque), deux textures « rocheuses » proches |
| `im3` | 3 | Frontière en forme d'étoile, texture à chevrons avec une ligne centrale |
| `im4` | 4 | Frontières obliques et courbes, textures de nature variée |

## 5. Résultats

| Image | Régions obtenues | Observations |
|---|---|---|
| `im1` | 6 | Les 6 textures sont séparées ; frontières légèrement imprécises près des séparateurs blancs |
| `im2` | 3 | Disque, diagonale et fond bien segmentés |
| `im3` | 3 | Étoile bien détectée ; frontière gauche un peu décalée |
| `im4` | 4 | Les 4 textures sont retrouvées avec des frontières cohérentes |

Comparaison sur `im2` : la LPE appliquée sur le gradient de l'image brute donne **13 867 régions** (sur-segmentation massive) ; avec le relief de Gabor et les marqueurs : **3 régions**.

## 6. Analyse

- **Lissage de l'énergie** : sans lissage le relief est bruité (fausses crêtes) ; un lissage trop fort épaissit et décale les frontières. Un σ_lissage ≈ σ_Gabor est un bon compromis (voir la section 10 du notebook).
- **Marqueurs** : indispensables. K-means + érosion donne exactement *k* régions ; avec h-minima, plus *h* est grand, moins il y a de régions (voir la section 9 du notebook).
- **Nombre de filtres** : plus d'orientations et de fréquences affinent la distinction entre textures, au prix du temps de calcul ; l'ACP limite ce coût.

## 7. Limites et améliorations

- Frontières légèrement décalées à cause du lissage (compromis précision / robustesse).
- Textures proches pouvant être confondues.
- La méthode K-means suppose que le nombre de textures *k* est connu.
- Pistes : lissage adaptatif à la fréquence, fusion de régions voisines (graphe d'adjacence), ajout de la couleur, raffinement local des frontières.

## 8. Technologies

Python · NumPy · OpenCV · SciPy · scikit-image · scikit-learn · Matplotlib
