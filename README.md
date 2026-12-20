# Mawja — site public

Pages publiques de l'application Mawja (radios du monde), servies par GitHub Pages :

- `index.html` : page de téléchargement de l'app Android (FR / EN / AR selon la langue
  du visiteur). Le bouton pointe toujours vers la dernière version :
  `releases/latest/download/mawja.apk` ; version, date, taille et nouveautés sont lues
  depuis l'API GitHub.
- `privacy/` : politique de confidentialité (FR / EN / AR), dont l'adresse est donnée
  aux stores (Galaxy Store, Google Play).

Le code de l'application est dans un dépôt séparé (privé). La source de la politique de
confidentialité y est aussi (`store/privacy/index.html`) : garder les deux identiques.

Adresse une fois GitHub Pages activé (branche `main`, dossier racine) :
<https://nidhalmouldi.github.io/mawja/privacy/>

## Nouvelles versions

Les releases de ce dépôt sont créées automatiquement par la build de l'app (dépôt
privé) à chaque tag `vX.Y.Z` : l'APK y est joint sous le nom fixe `mawja.apk`, et
le message du tag sert de notes de version. Rien à modifier ici à la main.
