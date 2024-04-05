### Activité des Utilisateurs sur 12 Mois (`retention_user_activity_12_months`)
Metabase [ici](https://stats.tchap.incubateur.net/question/notebook#eyJkYXRhc2V0X3F1ZXJ5Ijp7ImRhdGFiYXNlIjoyLCJxdWVyeSI6eyJzb3VyY2UtdGFibGUiOjI4fSwidHlwZSI6InF1ZXJ5In0sImRpc3BsYXkiOiJ0YWJsZSIsInZpc3VhbGl6YXRpb25fc2V0dGluZ3MiOnt9fQ==) 

**Description** : La table `retention_user_activity_12_months` est essentielle pour suivre l'activité des utilisateurs sur une période de 12 mois, offrant une perspective longitudinale sur l'engagement des utilisateurs. Chaque colonne représente l'activité d'un utilisateur pour un mois donné, permettant d'analyser comment l'activité varie au fil du temps.

**Colonnes** :
- `user_id` (VARCHAR) : Identifiant unique de chaque utilisateur, permettant de lier les données d'activité aux comptes utilisateurs spécifiques.
- `mois_minus_12` à `mois_minus_1` (INTEGER) : Ces colonnes représentent l'activité de l'utilisateur pour chaque mois, commençant 12 mois auparavant (`mois_minus_12`) jusqu'au mois précédent (`mois_minus_1`). Les valeurs dans ces colonnes peuvent indiquer la présence ou l'absence d'activité, ou potentiellement mesurer le niveau d'engagement.

**Utilisation** :
- **Analyse de la Rétention et de l'Engagement** : En examinant les tendances d'activité mensuelles, les analystes peuvent identifier des modèles de rétention ou d'attrition, offrant des insights sur les facteurs qui influencent l'engagement à long terme.
- **Segmentation des Utilisateurs** : Cette table permet de segmenter les utilisateurs en fonction de leur comportement d'activité au cours de l'année, facilitant des stratégies ciblées pour améliorer la rétention.
- **Planification Stratégique** : Les données fournissent une base solide pour la planification stratégique en matière d'amélioration de produit, de marketing et de support utilisateur, visant à augmenter l'engagement et la satisfaction des utilisateurs.

**Exemple de Requête** :
La requête SQL suivante extrait un ensemble de données complet pour une analyse détaillée, idéale pour des études approfondies sur l'engagement des utilisateurs :
```sql
SELECT
  "public"."retention_user_activity_12_months"."user_id" AS "user_id",
  "public"."retention_user_activity_12_months"."mois_minus_12" AS "mois_minus_12",
  ...
  "public"."retention_user_activity_12_months"."mois_minus_1" AS "mois_minus_1"
FROM
  "public"."retention_user_activity_12_months"
LIMIT
  1048575
