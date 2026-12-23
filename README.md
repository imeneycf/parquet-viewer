# Extraction SIAAP – Visualiseur Parquet

Application Marimo pour consulter les spécifications techniques extraites des fiches PDF.

**Lien :** https://imeneycf.github.io/parquet-viewer/

## Ce qu'on y trouve

- **Résumé** : le nombre d'équipements et de valeurs par statut, pour chaque PDF
- **Un onglet par PDF** : les valeurs extraites, avec une ligne par équipement
- **Contrôle** : pour chaque valeur, son statut, la page et le texte lu dans le PDF

Code couleur : vert = OK, orange = à vérifier, rouge = non trouvé.

## Comment ça marche

```
SharePoint → Power Automate → GitHub → appli Marimo
```

Quand un `.parquet` est déposé dans le dossier SharePoint, Power Automate l'envoie dans ce dépôt et met à jour `index.json`. L'application lit ce fichier à l'ouverture pour savoir quoi charger.

Il faut compter 1 à 2 minutes avant de voir les nouvelles données (Ctrl+F5 si la page ne bouge pas).

## Les fichiers

| Fichier | Rôle |
|---|---|
| `index.html` et `assets/` | L'application exportée depuis Marimo |
| `*.parquet` | Les données, un fichier par PDF |
| `_controle.parquet` | Les statuts (couleurs et onglet Contrôle) |
| `index.json` | La liste des fichiers à charger |
| `.nojekyll` | Nécessaire pour que GitHub Pages publie les fichiers commençant par `_` |

`index.json` est réécrit à chaque envoi, donc inutile de le modifier à la main.

## Mettre à jour l'application

Le notebook `extraction_siaap.py` n'est pas dans ce dépôt. Après une modification, il faut le réexporter :

```bash
marimo export html-wasm sorties/extraction_siaap.py -o index.html --mode run
```

Ensuite, dans `index.html`, remplacer les chemins des ressources par ceux du CDN jsDelivr (Marimo 0.25.2). C'est à refaire à chaque export. Puis publier `index.html` et `assets/` ensemble.
