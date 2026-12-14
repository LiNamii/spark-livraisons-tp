# TP Spark - Livraisons

Extrait de travail pour la revue des premieres questions du TP.

## Configuration Spark

- Spark 3.5.7 dans les conteneurs du projet.
- Master Spark : `spark://spark-master:7077`.
- Port RPC du master publie sur l'hote : `7077`.
- Interface Web du master : port `8080`.
- Un worker configure avec 2 coeurs et 3 Go de memoire.
- Le notebook cree explicitement sa session sur ce master; il n'utilise pas de session locale.

## Demarrage

```powershell
docker compose up -d
```

Les fichiers de donnees de l'exercice ne sont pas inclus dans cet extrait. Les placer dans `data/` avec l'arborescence attendue par le notebook.
