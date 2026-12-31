# Séjour en 3D

Page unique (`index.html`, Three.js r128) qui montre un séjour/cuisine de 4,61 × 5,54 m
aux dimensions du plan, avec des meubles à déplacer et à redimensionner.

- Lancer : ouvrir `index.html` dans un navigateur (Three.js est chargé depuis cdnjs).
- Dimensions de la pièce : constantes `W`, `L`, `H` et `ZONES` dans le script, en mètres.
  Elles viennent du plan à 5 cm près ; la hauteur du plafond (2,50 m) est supposée.
- Dispositions proposées : tableau `PLANS`.
- Les changements de l'utilisateur restent dans son navigateur (`localStorage`, clé `sejour3d-v1`).
- Page publiée en privé sur claude.ai.
