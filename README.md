# Extraction SIAAP – Visualiseur Parquet

Tableau de bord interactif des spécifications techniques extraites de fiches PDF.

**Application :** https://imeneycf.github.io/parquet-viewer/

## Contenu

- **Résumé** : nombre d'équipements et de valeurs par statut, pour chaque PDF
- **Un onglet par PDF** : les valeurs extraites, une ligne par équipement
- **Contrôle** : le statut de chaque valeur, sa page et le texte lu dans le PDF

| Couleur | Statut |
|---|---|
| Vert | OK |
| Orange | À vérifier |
| Rouge | Non trouvé |

## Fonctionnement

```
SharePoint  →  Power Automate  →  GitHub  →  Application Marimo
(.parquet)     (envoi auto)       (Pages)    (dans le navigateur)
```

1. Un nouveau fichier `.parquet` est déposé dans le dossier SharePoint.
2. Power Automate l'envoie dans ce dépôt et met à jour `index.json`.
3. À l'ouverture, l'application lit `index.json` et charge les fichiers listés.

Les nouvelles données apparaissent après 1 à 2 minutes (Ctrl+F5 pour actualiser).

## Fichiers du dépôt

| Fichier | Rôle |
|---|---|
| `index.html` | Application Marimo exportée en WebAssembly |
| `index.json` | Liste des `.parquet` à charger (générée automatiquement) |
| `*.parquet` | Données extraites, un fichier par PDF |
| `_controle.parquet` | Statuts utilisés pour les couleurs et l'onglet Contrôle |
| `assets/` | Ressources de l'interface Marimo |
| `.nojekyll` | Permet à GitHub Pages de publier les fichiers commençant par `_` |

Ne pas modifier `index.json` à la main : il est réécrit à chaque envoi.

## Mettre à jour l'application

Après modification du notebook `extraction_siaap.py` (non inclus dans ce dépôt) :

```bash
marimo export html-wasm sorties/extraction_siaap.py -o index.html --mode run
```

Publier ensuite `index.html` et `assets/` ensemble. Dans la version en ligne, les chemins des ressources de `index.html` pointent vers le CDN jsDelivr (Marimo 0.25.2) : refaire ce remplacement après chaque export.

## Technologies

Marimo · Pyodide · Polars · PyArrow · Power Automate · GitHub Pages
