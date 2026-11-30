<p align="center"><img src="banner.svg" alt="Anime Editorial Scoring" width="100%"></p>

Une plateforme de streaming veut savoir quelles séries mettre en avant. Une série très bien notée peut pourtant avoir des épisodes très inégaux, alors j'ai construit un score qui compte aussi la régularité.

Projet individuel, février 2026. L'étude de cas est sur [mon portfolio](https://portfolio-ay-kh.netlify.app/project-anime-scoring.html).

## Le calcul

```python
# écart entre le meilleur et le pire épisode
df['Ecart'] = df['Note_Meilleur_Ep'] - df['Note_Pire_Ep']

# plus c'est proche de 10, plus la série est régulière
df['Regularite'] = 10 - df['Ecart']

# 60 % note du public, 40 % régularité
df['Score_Qualite'] = 0.6 * df['Note_Globale'] + 0.4 * df['Regularite']
```

## Le classement

| Rang | Série | Score | Note du public | Régularité |
|:-:|---|:-:|:-:|:-:|
| 1 | Frieren: Beyond Journey's End | 8,74 | 9,3 | 7,9 |
| 2 | Your Lie in April | 8,72 | 8,6 | 8,9 |
| 3 | Steins;Gate | 8,70 | 9,1 | 8,1 |
| 4 | Vinland Saga | 8,68 | 8,8 | 8,5 |
| 5 | Mushishi | 8,66 | 8,7 | 8,6 |

Your Lie in April passe devant Steins;Gate alors que le public le note moins bien, parce que ses épisodes sont plus réguliers.

Le studio le plus régulier en moyenne est Artland, devant des studios bien plus connus. On voit aussi que plus une série est longue, moins elle est régulière, et que Frieren et Claymore ressortent comme des valeurs sûres.

<p align="center"><img src="visuels/anime-matrice.webp" width="70%" alt="Note du public comparée au score calculé, une bulle par série"></p>

## Les fichiers

| Fichier | Contenu |
|---|---|
| `Untitled1.ipynb` | Le notebook : nettoyage, nouvelles colonnes, score et graphiques |
| `clean_data_set.csv` | Les 72 séries après nettoyage |
| `animes_final_score.csv` | Le résultat, avec le score de chaque série |

## Outils

Python, Pandas, NumPy, Seaborn, Matplotlib et Jupyter.
