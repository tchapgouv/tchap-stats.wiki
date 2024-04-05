### Statistiques des Déclarations PostgreSQL (`pg_stat_statements`)
Metabase [ici](https://stats.tchap.incubateur.net/question/notebook#eyJkYXRhc2V0X3F1ZXJ5Ijp7ImRhdGFiYXNlIjoyLCJxdWVyeSI6eyJzb3VyY2UtdGFibGUiOjEwfSwidHlwZSI6InF1ZXJ5In0sImRpc3BsYXkiOiJ0YWJsZSIsInZpc3VhbGl6YXRpb25fc2V0dGluZ3MiOnt9fQ==)

**Description** : La table `pg_stat_statements` fait partie de l'extension PostgreSQL `pg_stat_statements`, conçue pour suivre les statistiques d'exécution de toutes les instructions SQL exécutées par un serveur. Elle est cruciale pour l'analyse de la performance de la base de données, permettant d'identifier et d'optimiser les requêtes consommant le plus de ressources.

**Colonnes** :
- `userid`, `dbid`: Identifiants de l'utilisateur et de la base de données où l'instruction a été exécutée.
- `queryid`: Identifiant unique pour chaque requête, basé sur un hash du texte de la requête.
- `query`: Texte de la requête SQL.
- `plans`, `total_plan_time`, `min_plan_time`, `max_plan_time`, `mean_plan_time`, `stddev_plan_time`: Statistiques liées à la planification de l'exécution des requêtes.
- `calls`: Nombre de fois que l'instruction a été exécutée.
- `total_exec_time`, `min_exec_time`, `max_exec_time`, `mean_exec_time`, `stddev_exec_time`: Temps d'exécution total et statistiques de temps pour les appels.
- `rows`: Nombre total de lignes retournées ou affectées.
- `shared_blks_hit`, `shared_blks_read`, `shared_blks_dirtied`, `shared_blks_written`: Statistiques sur les blocs de données partagés accédés par les requêtes.
- `local_blks_hit`, `local_blks_read`, `local_blks_dirtied`, `local_blks_written`, `temp_blks_read`, `temp_blks_written`: Statistiques sur les blocs de données locaux et temporaires.
- `blk_read_time`, `blk_write_time`: Temps passé à lire et à écrire sur disque.
- `wal_records`, `wal_fpi`, `wal_bytes`: Statistiques sur l'écriture dans le WAL (Write-Ahead Logging).

**Utilisation** :
- **Optimisation des Requêtes** : Identifier les requêtes les plus gourmandes en ressources pour les optimiser, réduisant ainsi le temps de réponse et la charge sur le serveur.
- **Analyse de Performance** : Évaluer la performance globale de la base de données en analysant les tendances dans les temps d'exécution et l'utilisation des ressources.
- **Suivi des Changements** : Observer l'impact des modifications de l'indexation, des schémas ou des configurations sur la performance des requêtes.

**Notes :**

- L'utilisation de cette table nécessite l'activation de l'extension pg_stat_statements dans PostgreSQL.
- Les données doivent être régulièrement analysées et la vue peut nécessiter des rafraîchissements pour capturer les nouvelles statistiques d'exécution après des optimisations.

**Exemple de Requête** :
La requête SQL suivante permet d'extraire un vaste ensemble de données pour une analyse détaillée :
```sql
SELECT
  "public"."pg_stat_statements"."userid" AS "userid",
  ...
  "public"."pg_stat_statements"."wal_bytes" AS "wal_bytes"
FROM
  "public"."pg_stat_statements"
LIMIT
  1048575
