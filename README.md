# Modèle de rapport statistique

Ce modèle de rapport de recherche clinique produit un PDF avec Quarto,
LuaLaTeX et la classe KOMA-Script `scrreprt`. Il comprend une page de garde,
un tableau `gtsummary` et une figure `ggplot2` sur des données fictives.

## Prérequis

- Quarto et R (version 4.1 ou ultérieure) ;
- une distribution LaTeX comprenant LuaLaTeX, KOMA-Script et les packages
  LaTeX utilisés par Quarto et les tableaux (par exemple TinyTeX) ;
- les packages R `knitr`, `rmarkdown`, `tidyverse`, `gtsummary` et `gt`.

Installer les packages R si nécessaire :

```r
install.packages(c("knitr", "rmarkdown", "tidyverse", "gtsummary", "gt"))
```

## Utilisation

Depuis la racine du dépôt :

```sh
quarto render rapport.qmd --to pdf
```

Le résultat est `rapport.pdf`. Modifier les métadonnées et le bloc `publishers`
en début de `rapport.qmd` pour renseigner la page de garde. Remplacer ensuite
les données fictives et les sections d'exemple par celles du projet ; adapter
les statistiques et les réglages graphiques au plan d'analyse.
