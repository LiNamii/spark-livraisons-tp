# TP Spark - Livraisons

Notebook local complet de l'exercice et configuration Docker/Spark du projet.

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

Les donnees de l'exercice se trouvent dans `data/`. Elles sont ignorees par Git et ne sont pas publiees.
