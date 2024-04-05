### Activité Dernière par Mois (`retention_last_activity_per_month`)

Accessible ici dans metabase [ici](https://stats.tchap.incubateur.net/question/notebook#eyJkYXRhc2V0X3F1ZXJ5Ijp7ImRhdGFiYXNlIjoyLCJxdWVyeSI6eyJzb3VyY2UtdGFibGUiOjI5fSwidHlwZSI6InF1ZXJ5In0sImRpc3BsYXkiOiJ0YWJsZSIsInZpc3VhbGl6YXRpb25fc2V0dGluZ3MiOnt9fQ==)



**Description** : La table `retention_last_activity_per_month` est conçue pour enregistrer la date de la dernière activité des utilisateurs sur une base mensuelle. Cette information est cruciale pour évaluer l'engagement des utilisateurs et identifier les tendances d'activité ou d'inactivité au fil du temps.

**Colonnes** :
- `user_id` (VARCHAR) : Identifiant unique pour chaque utilisateur. Cette colonne permet de lier les données d'activité à des comptes utilisateurs spécifiques.
- `last_activity_month` (TIMESTAMP) : Horodatage de la dernière activité de l'utilisateur, tronqué au mois le plus proche. Cette colonne fournit une vue d'ensemble de l'engagement utilisateur au fil du temps, permettant d'identifier à quel moment les utilisateurs deviennent inactifs ou reprennent leur activité.

**Utilisation** :
- **Analyse de l'Engagement** : En examinant `last_activity_month`, les entreprises peuvent mesurer l'engagement des utilisateurs au fil du temps, identifiant les périodes de haute et basse activité.
- **Identification des Utilisateurs Inactifs** : Cette table aide à identifier les utilisateurs qui n'ont pas été actifs récemment, ce qui est utile pour les campagnes de réengagement ou pour analyser les taux de désabonnement.
- **Planification de Contenu et Fonctionnalités** : Comprendre quand les utilisateurs sont le plus actifs peut guider la planification des sorties de contenu, des mises à jour de fonctionnalités, ou des campagnes marketing.

**Exemple de Requête** :
La requête SQL suivante extrait un vaste ensemble de données pour une analyse approfondie, idéale pour les initiatives d'analyse de données à grande échelle :
```sql
SELECT
  "public"."retention_last_activity_per_month"."user_id" AS "user_id",
  "public"."retention_last_activity_per_month"."last_activity_month" AS "last_activity_month"
FROM
  "public"."retention_last_activity_per_month"
LIMIT
  1048575
