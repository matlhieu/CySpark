# CySpark

Analyse de la distribution d'électricité à partir d'un fichier CSV : pour chaque station, le programme compare la capacité et la consommation.

*Shell and C tool that aggregates power-grid data from a CSV file, using an AVL tree.*

**Projet d'équipe (3 personnes), CY Tech, 2024-2025** · C · Shell · Make · awk

## Fonctionnement

1. `c-wire.sh` vérifie les arguments et filtre les lignes utiles avec `grep`, `tr` et `cut`.
2. Le programme C additionne capacité et consommation par station dans un **arbre AVL**. L'arbre reste équilibré, donc chaque insertion se fait en O(log n).
3. Le résultat est trié par capacité et écrit dans un fichier CSV.

## Utilisation

Il faut Linux (ou WSL), `gcc` et `make`.

```sh
bash c-wire.sh <fichier> <station> <consommateur> [centrale]
bash c-wire.sh tests/test_wire.dat lv all
```

| Argument | Valeurs |
|---|---|
| station | `hvb`, `hva`, `lv` |
| consommateur | `comp`, `indiv`, `all` (`hvb` et `hva` acceptent seulement `comp`) |
| centrale | numéro de centrale, facultatif |

`lv all` crée aussi `lv_all_minmax.csv`, avec les 10 premières et les 10 dernières stations selon l'écart entre consommation et capacité. L'aide s'affiche avec `-h`.

## Organisation

```
c-wire.sh     script principal
codeC/        programme C et Makefile
codeShell/    logo de démarrage
docs/         rapport de projet et aide
tests/        jeu de test et résultats attendus
```

## Répartition

- **Mathieu** : arbre AVL et programme C, Makefile, puis participation au script Shell
- **Habilan et Jude** : script Shell

## Limite

Relancer la même commande remplace le résultat précédent.
