# Mini-étude import-export

Traitement de données d'un transitaire : génération de dossiers d'expédition fictifs, nettoyage, indicateurs et synthèse d'une page.
Le détail de la démarche est dans le notebook.

## Contenu

| Fichier | Rôle |
|---|---|
| `Mini_etude_import_export.ipynb` | Notebook complet, de la génération à la synthèse |
| `dossiers_bruts.xls` | Données brutes, avec erreurs de saisie |
| `dossiers_propres.xls` | Données nettoyées |
| `graphiques.png` | Graphiques des indicateurs |
| `synthese_1_page.pdf` | Résumé final d'une page |

## Exécution

```bash
pip install pandas numpy matplotlib jupyter
jupyter notebook Mini_etude_import_export.ipynb
```

L'exécution régénère les données au format `.csv`, ainsi que le graphique et le PDF. La graine aléatoire est fixée, donc les résultats sont identiques à chaque exécution.

> Données fictives, générées pour l'exercice par une IA.
