### Résumé des Visites Utilisateurs (`user_visit_summary`)
metabase [ici](https://stats.tchap.incubateur.net/question/notebook#eyJkYXRhc2V0X3F1ZXJ5Ijp7ImRhdGFiYXNlIjoyLCJxdWVyeSI6eyJzb3VyY2UtdGFibGUiOjE0fSwidHlwZSI6InF1ZXJ5In0sImRpc3BsYXkiOiJ0YWJsZSIsInZpc3VhbGl6YXRpb25fc2V0dGluZ3MiOnt9fQ==)

**Description** : La table `user_visit_summary` fournit un résumé concis de l'activité des utilisateurs, en mettant en évidence le mois de la première et de la dernière visite. Cela permet d'obtenir un aperçu rapide de l'engagement utilisateur sur la durée, essentiel pour évaluer la fidélité des utilisateurs et l'efficacité des stratégies d'engagement.

**Colonnes** :
- `user_id` (VARCHAR) : Identifiant unique pour chaque utilisateur, permettant un suivi précis de l'activité individuelle.
- `first_visit_month` (DATE) : Le mois de la première visite de l'utilisateur, offrant des insights sur le moment où les utilisateurs commencent à interagir avec l'application.
- `last_visit_month` (DATE) : Le mois de la dernière visite enregistrée, crucial pour identifier les utilisateurs potentiellement inactifs ou les périodes de désengagement.
- `instance` (VARCHAR) : Identifie l'instance de l'application que l'utilisateur a visitée, utile pour analyser l'engagement à travers différentes sections ou versions de l'application.
- `domain` (VARCHAR) : Le domaine associé à l'instance visitée, permettant une analyse par segment de marché ou localisation géographique.

**Utilisation** :
- **Analyse de la Durée de Vie de l'Utilisateur** : En examinant les mois de la première et de la dernière visite, les analystes peuvent calculer la durée de vie de l'engagement des utilisateurs avec l'application, identifiant ainsi les facteurs qui peuvent prolonger ou réduire cette durée.
- **Identification des Utilisateurs à Risque** : Les utilisateurs dont la `last_visit_month` est significativement éloignée de la date actuelle peuvent être considérés comme à risque de désengagement, ciblés pour des campagnes de réengagement.
- **Segmentation des Utilisateurs** : Cette table permet de segmenter les utilisateurs en fonction de leur fidélité ou de leur activité au fil du temps, offrant une base pour des stratégies marketing personnalisées.

**Notes :**

- La précision des périodes de première et dernière visite est essentielle pour l'exactitude de l'analyse. Assurez-vous que ces données sont régulièrement mises à jour pour refléter les interactions les plus récentes des utilisateurs.
- L'analyse des tendances au fil du temps peut nécessiter une combinaison de techniques statistiques et d'analyse de données pour interpréter efficacement les schémas d'engagement des utilisateurs.

**Exemple de Requête** :
La requête SQL suivante extrait un vaste ensemble de données pour une analyse approfondie :
```sql
SELECT
  "public"."user_visit_summary"."user_id" AS "user_id",
  "public"."user_visit_summary"."first_visit_month" AS "first_visit_month",
  "public"."user_visit_summary"."last_visit_month" AS "last_visit_month",
  "public"."user_visit_summary"."instance" AS "instance",
  "public"."user_visit_summary"."domain" AS "domain"
FROM
  "public"."user_visit_summary"
LIMIT
  1048575