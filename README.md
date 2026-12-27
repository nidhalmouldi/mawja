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

## Stations sponsorisées

`sponsors.json` liste les stations qui paient pour apparaître en tête d'« À la une »
dans l'app, avec l'étiquette « Sponsorisé ». L'app le lit à chaque lancement : une
modification est visible sans republier l'app (après quelques minutes de cache GitHub
Pages).

```json
{
  "stations": [
    {"uuid": "identifiant Radio Browser", "countries": ["TN"], "until": "2027-03-31"},
    {"uuid": "autre identifiant"}
  ]
}
```

- `uuid` (obligatoire) : identifiant de la station dans Radio Browser. Il apparaît
  dans l'adresse de sa fiche sur <https://www.radio-browser.info>.
- `countries` (facultatif) : codes pays où la station est mise en avant (quand
  l'utilisateur a choisi ce pays). Absent : partout, y compris en « monde entier ».
- `until` (facultatif) : dernier jour de mise en avant, inclus (AAAA-MM-JJ).

Deux stations sponsorisées au plus sont affichées à la fois, dans l'ordre du fichier.
Une entrée mal écrite est ignorée, sans bloquer les autres.

## Logos des stations

Beaucoup de stations n'ont pas de logo dans Radio Browser (deux sur trois en Tunisie).
L'app complète avec `logos.json`, qu'elle lit à chaque lancement :

- `logos.json` : **généré**, ne pas modifier à la main. Le workflow « Index des
  logos » du dépôt de l'app le reconstruit chaque lundi : pour chaque station
  populaire dont le logo est absent, mort ou flou, il récupère celui de son site
  (icônes, logo de l'en-tête, image de partage), sinon le favicon connu de Google,
  sinon le logo de son article Wikipédia.
- `logos/auto/` : **généré**, copies carrées (PNG 256 × 256) des logos trouvés,
  référencées par `logos.json`.
- `logos-manual.json` : logos choisis **à la main**, toujours prioritaires.

```json
{"logos": {"identifiant Radio Browser": "https://nidhalmouldi.github.io/mawja/logos/ma-radio.png"}}
```

Le rapport de chaque exécution du workflow (onglet *Actions* du dépôt de l'app) liste,
par pays, les stations encore sans logo avec leur identifiant. L'image peut être
déposée dans le dossier `logos/` de ce dépôt (PNG, JPEG ou WebP carré, au moins
128 × 128). Prise en compte à la prochaine exécution du workflow (ou en la lançant à
la main).
