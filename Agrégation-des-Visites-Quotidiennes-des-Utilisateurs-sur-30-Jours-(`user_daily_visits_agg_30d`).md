### Agrégation des Visites Quotidiennes des Utilisateurs sur 30 Jours (`user_daily_visits_agg_30d`)

Accessible ici dans metabase [ici](https://stats.tchap.incubateur.net/question#eyJkYXRhc2V0X3F1ZXJ5Ijp7ImRhdGFiYXNlIjoyLCJxdWVyeSI6eyJzb3VyY2UtdGFibGUiOjE2fSwidHlwZSI6InF1ZXJ5In0sImRpc3BsYXkiOiJ0YWJsZSIsInZpc3VhbGl6YXRpb25fc2V0dGluZ3MiOnt9fQ==)

**Description**: Cette vue matérialisée compile les données de visites quotidiennes des utilisateurs, agrégées par jour, sur une période récente de 30 jours. Elle distingue les visites en fonction du type d'appareil utilisé (web, mobile, autres), offrant une vue d'ensemble de l'engagement utilisateur à court terme.

**Structure**:
- `day`: La date de la visite, tronquée au jour le plus proche.
- `user_id`: L'identifiant unique associé à chaque utilisateur.
- `instance`: L'instance de l'application que l'utilisateur a visitée.
- `domain`: Le domaine correspondant à l'instance de l'application.
- `visits_count`: Le nombre total de visites enregistrées pour chaque jour.
- `web_visits_count`: Le nombre de visites réalisées via des navigateurs web.
- `mobile_visits_count`: Le nombre de visites effectuées depuis des applications mobiles, selon des critères spécifiques de `user_agent`.
- `other_visits_count`: Le nombre de visites qui ne correspondent pas aux catégories web ou mobile.

**Indexes**:
- Création d'indexes sur `user_id`, `day`, `instance`, et `domain` pour optimiser les requêtes filtrant par ces champs.
- Indexation des `visits_count`, `web_visits_count`, `mobile_visits_count`, et `other_visits_count` pour améliorer les performances des analyses de volume de visites.

**Rafraîchissement de la Vue**:
- Un rafraîchissement régulier de la vue matérialisée avec `REFRESH MATERIALIZED VIEW user_daily_visits_agg_30d;` est nécessaire pour inclure les données de visite les plus actuelles et maintenir l'exactitude des analyses à court terme.

**Usage Analytique**:
- Cette vue offre des insights précieux sur les tendances de l'engagement des utilisateurs sur une base mensuelle, permettant d'identifier rapidement les changements dans les habitudes d'utilisation ou l'efficacité des campagnes marketing.
- Les données servent également à ajuster les stratégies de contenu et de fonctionnalités pour mieux répondre aux préférences et besoins des utilisateurs.

