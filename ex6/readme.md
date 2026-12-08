# EX6:
La segmentation des images texturées par la  méthode ligne de partage des eaux (LPE) ne s'applique pas directement sur l'image brute, car une texture présente des variations d'intensité locales qui créeraient une sur-segmentation.   La démarche consiste à transformer l'information de texture en une image de relief sur laquelle l'algorithme de LPE peut opérer efficacement. 

Proposer une méthode de segmentation des images texturées en faisant appel à la banque des filtres de Gabor pour créer l'image relief. L'objectif est de générer une image où les frontières entre textures différentes apparaissent comme des crêtes (valeurs élevées), et où les zones de texture homogène apparaissent comme des vallées (valeurs basses).

spus forme readmefile

# EX6 — Segmentation des images texturées par la ligne de partage des eaux (LPE) avec les filtres de Gabor

## 1. Objectif

L'objectif de cet exercice est de proposer une méthode de segmentation des images texturées en utilisant la **banque de filtres de Gabor** pour construire une image de relief adaptée à l'algorithme de la ligne de partage des eaux (LPE).

L'application directe de la LPE sur une image brute peut provoquer une sur-segmentation en raison des variations locales d'intensité présentes dans les textures.

Pour résoudre ce problème, nous allons exploiter les caractéristiques fréquentielles et orientationnelles des filtres de Gabor afin de distinguer les différentes régions texturées.

L'objectif est de générer une image de relief dans laquelle :

- Les frontières entre différentes textures apparaissent comme des **crêtes (valeurs élevées)**.
- Les régions présentant une texture homogène apparaissent comme des **vallées (valeurs faibles)**.

## 2. Principe de la méthode proposée

La méthode repose sur les étapes suivantes :

1. Prétraitement de l'image.
2. Application d'une banque de filtres de Gabor.
3. Calcul des réponses énergétiques des filtres.
4. Construction d'une représentation caractéristique de la texture.
5. Génération de l'image de relief.
6. Application de l'algorithme de ligne de partage des eaux.
7. Visualisation et analyse des résultats.

## 3. Étapes de réalisation

### Étape 1 : Prétraitement de l'image

- Charger l'image texturée.
- Convertir l'image en niveaux de gris si nécessaire.
- Normaliser les intensités des pixels.

### Étape 2 : Construction de la banque de filtres de Gabor

Créer une banque de filtres de Gabor avec différentes orientations et fréquences.

Chaque filtre permet de détecter certaines caractéristiques de texture :

- **Orientations :** détecter les structures selon différentes directions.
- **Fréquences :** identifier les textures fines et grossières.
- **Échelles :** analyser les textures à différentes résolutions.

Exemple de paramètres :

| Paramètre | Valeurs proposées |
|---|---|
| Orientations | 0°, 45°, 90°, 135° |
| Fréquences | 0.05, 0.1, 0.2, 0.3 |
| Sigma | 2 à 4 |
| Gamma | 0.5 |

### Étape 3 : Calcul des réponses énergétiques

Appliquer chaque filtre de Gabor sur l'image.

Pour chaque pixel, calculer l'énergie de réponse des filtres afin d'obtenir un vecteur de caractéristiques décrivant sa texture.

L'énergie peut être calculée à partir de la réponse du filtre :

\[
E_{i}(x,y)=|G_i * I(x,y)|^2
\]

Où :

- \(I\) représente l'image originale.
- \(G_i\) représente le filtre de Gabor numéro \(i\).
- \(*\) désigne l'opération de convolution.

### Étape 4 : Construction de la représentation texturale

Combiner les différentes réponses énergétiques pour construire une représentation multidimensionnelle de la texture.

Une normalisation des réponses peut être effectuée afin d'éviter qu'un filtre domine les autres.

### Étape 5 : Génération de l'image de relief

Calculer les différences entre les caractéristiques texturales des pixels voisins.

Une méthode possible consiste à utiliser le gradient de la représentation texturale :

\[
R(x,y)=\sqrt{
\sum_i \left(\frac{\partial E_i}{\partial x}\right)^2+
\left(\frac{\partial E_i}{\partial y}\right)^2
}
\]

L'image obtenue représente le relief :

- Valeurs faibles : régions texturales homogènes.
- Valeurs élevées : transitions entre différentes textures.

Appliquer éventuellement un filtre gaussien pour réduire les petites variations et limiter la sur-segmentation.

### Étape 6 : Segmentation par ligne de partage des eaux

Appliquer l'algorithme LPE sur l'image de relief obtenue.

La LPE considère l'image comme une surface topographique :

- Les vallées représentent les régions.
- Les crêtes représentent les frontières entre les régions.

Pour améliorer le résultat, il est possible d'utiliser des marqueurs afin de contrôler le nombre de régions générées.

### Étape 7 : Visualisation des résultats

Afficher les résultats intermédiaires et finaux :

1. Image originale.
2. Réponses des filtres de Gabor.
3. Image de relief.
4. Résultat de la segmentation par LPE.
5. Image originale avec les frontières de segmentation superposées.

## 4. Technologies et bibliothèques

- **Python** : langage de programmation.
- **OpenCV** : traitement d'image et filtres de Gabor.
- **NumPy** : calcul numérique et manipulation des matrices.
- **Matplotlib** : visualisation des résultats.
- **Scikit-image** : algorithme de ligne de partage des eaux et opérations morphologiques.

## 5. Résultat attendu

La méthode doit permettre de produire une segmentation dans laquelle les régions de texture similaire sont regroupées et les frontières entre textures différentes sont correctement détectées.

L'utilisation des filtres de Gabor permet de réduire l'influence des variations locales d'intensité et de construire une image de relief plus pertinente pour l'algorithme LPE.

## 6. Conclusion

L'utilisation d'une banque de filtres de Gabor constitue une approche efficace pour analyser les textures et construire une image de relief adaptée à la segmentation par ligne de partage des eaux.

Cette approche permet de mieux distinguer les régions texturales homogènes des zones de transition, tout en limitant le problème de sur-segmentation rencontré lors de l'application directe de la LPE sur les images originales.