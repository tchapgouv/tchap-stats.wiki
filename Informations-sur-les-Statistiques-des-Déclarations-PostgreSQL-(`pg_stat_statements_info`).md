### Informations sur les Statistiques des Déclarations PostgreSQL (`pg_stat_statements_info`)
metabase [ici](https://stats.tchap.incubateur.net/question/notebook#eyJkYXRhc2V0X3F1ZXJ5Ijp7ImRhdGFiYXNlIjoyLCJxdWVyeSI6eyJzb3VyY2UtdGFibGUiOjEzfSwidHlwZSI6InF1ZXJ5In0sImRpc3BsYXkiOiJ0YWJsZSIsInZpc3VhbGl6YXRpb25fc2V0dGluZ3MiOnt9fQ==)

**Description** : La table `pg_stat_statements_info` est destinée au suivi des statistiques d'exécution des déclarations dans PostgreSQL, fournissant des données essentielles pour l'analyse et l'optimisation des performances de la base de données. Elle enregistre les informations sur la désallocation des ressources et le réinitialisation des statistiques, aidant à identifier les requêtes gourmandes en ressources et à optimiser l'utilisation de la base de données.

**Colonnes** :
- `dealloc` (BIGINT) : Le nombre de désallocations de ressources effectuées, ce qui peut indiquer la fréquence à laquelle la base de données libère de la mémoire ou d'autres ressources.
- `stats_reset` (TIMESTAMP) : L'horodatage de la dernière réinitialisation des statistiques, permettant de comprendre à quel moment les données ont été remises à zéro pour commencer un nouveau cycle de collecte d'informations.

**Utilisation** :
- **Analyse des Performances** : En examinant les données de désallocation et les horodatages de réinitialisation, les administrateurs de base de données peuvent évaluer l'efficacité de la gestion des ressources et identifier les requêtes qui pourraient bénéficier d'une optimisation.
- **Suivi des Ressources** : Ces informations aident à surveiller comment et quand les ressources sont allouées et libérées, offrant des insights précieux sur le comportement de la base de données sous charge.
- **Optimisation de la Base de Données** : L'analyse régulière de ces statistiques supporte l'optimisation continue de la base de données, contribuant à améliorer les temps de réponse et à réduire la consommation de ressources.

**Notes :**

- Comprendre le contexte et l'impact de la désallocation de ressources nécessite une familiarité avec le fonctionnement interne de PostgreSQL et les spécificités de l'implémentation de la base de données en question.
- La réinitialisation des statistiques peut affecter l'interprétation des performances sur le long terme, il est donc important de tenir compte de la fréquence de cette réinitialisation lors de l'analyse des données.

**Exemple de Requête** :
La requête SQL suivante extrait un large ensemble de données pour une analyse approfondie des performances de la base de données :
```sql
SELECT
  "public"."pg_stat_statements_info"."dealloc" AS "dealloc",
  "public"."pg_stat_statements_info"."stats_reset" AS "stats_reset"
FROM
  "public"."pg_stat_statements_info"
LIMIT
  1048575
