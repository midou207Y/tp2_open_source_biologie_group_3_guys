# TP2 Open Source Biologie — Moussi Mohamed

**TP2 — Outils open source en biologie : séquences, modélisation, images et cartes**
Master 1 Biochimie appliquée · Logiciels libres et open source

Ce dépôt contient le notebook `Analyse_TP2.ipynb`, exécuté de bout en bout, qui couvre les 4 parties du TP :
analyse de séquences FASTA et arbre phylogénétique (Biopython), modélisation de l'expression d'un gène et du réseau A → B → C (export SBML),
segmentation/comptage d'objets sur une image et calcul du CTCF, modèle proies–prédateurs, et cartographie d'observations
(reprojection UTM 31N, tampon de 3 km, sélection par localisation).
Toutes les données sont **fictives** et servent uniquement à apprendre les outils.

## Relancer le notebook

```bash
pip install biopython numpy scipy matplotlib pandas pyproj shapely jupyter
jupyter notebook Analyse_TP2.ipynb      # ou ouvrir dans VS Code, puis « Run All »
```

## Contenu

| Fichier | Description |
|---|---|
| `Analyse_TP2.ipynb` | Notebook complet avec code, figures et observations (cellules Markdown) |
| `genes.fasta` | Séquences d'exemple (Partie 1.1) |
| `arbre.nwk` | Arbre phylogénétique au format Newick (Partie 1.2) |
| `modele_ABC.xml` | Modèle A → B → C au format SBML, importable dans COPASI (Partie 2.2) |
| `observations.csv`, `station.csv` | Données fictives d'observations près de Biskra (Partie 4.1) |
| `observations_utm32631.csv` | Observations reprojetées en EPSG:32631 avec la colonne `dans_tampon` |
| `carte_observations_Biskra.pdf` / `.png` | Carte exportée (légende, barre d'échelle, flèche du nord) |
| `figures/` | Graphiques : arbre, expression du gène, Time Course A→B→C, segmentation/comptage, Lotka-Volterra |

## Résultats principaux

- **Séquences :** gene1_demo — 39 pb, GC = 56,4 %, protéine de 7 aa (`MAIVMGR`) ; gene2_demo — 66 pb, GC = 51,5 %, protéine de 21 aa.
- **Arbre :** espèce la plus proche de *Homo sapiens* : *Pan troglodytes* ; la plus éloignée : *Drosophila*.
- **Expression du gène :** l'ARNm se stabilise à a/b = 10 ; avec b = 0,4 les niveaux d'ARNm (5) et de protéine (50) sont divisés par deux.
- **Réseau A → B → C :** l'intermédiaire **B** passe par un maximum (≈ 5,0 à t ≈ 3,5) puis diminue.
- **Comptage d'objets :** 51 objets sans Watershed, 60 avec Watershed.
- **CTCF :** 125 000 − 850 × 40 = **91 000**.
- **Lotka-Volterra :** quand alpha augmente, les oscillations sont plus amples et plus rapides.
- **Carte :** 24 observations sur 60 sont dans le tampon de 3 km autour de la Station.

## Note sur les logiciels graphiques

Les étapes COPASI, Fiji et QGIS ont été reproduites en Python avec des outils libres équivalents
(SciPy pour la simulation et le Watershed, `pyproj`/`shapely` — qui reposent sur PROJ et GEOS comme QGIS — pour la reprojection,
le tampon et la sélection). Le fichier `modele_ABC.xml` peut être ouvert dans COPASI (*File → Import SBML*) et les CSV
dans QGIS (*Ajouter une couche de texte délimité*) pour refaire les mêmes analyses dans l'interface graphique.

## Licence

Code sous licence **MIT** (voir `LICENSE`). Données et textes : CC-BY 4.0.
