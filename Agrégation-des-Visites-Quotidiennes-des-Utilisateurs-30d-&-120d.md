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
---
### Agrégation des Visites Quotidiennes des Utilisateurs sur 120 Jours (`user_daily_visits_agg_120d`)
Accessible ici dans metabase [ici](https://stats.tchap.incubateur.net/question#eyJkYXRhc2V0X3F1ZXJ5Ijp7ImRhdGFiYXNlIjoyLCJxdWVyeSI6eyJzb3VyY2UtdGFibGUiOjE5fSwidHlwZSI6InF1ZXJ5In0sImRpc3BsYXkiOiJ0YWJsZSIsInZpc3VhbGl6YXRpb25fc2V0dGluZ3MiOnt9fQ==) 

**Description**: Cette vue matérialisée agrège les données sur les visites quotidiennes des utilisateurs par utilisateur, par jour, sur les 120 derniers jours (environ 4 mois). Elle fournit une répartition détaillée des types de visites (web, mobile, autres), permettant une analyse approfondie de l'engagement des utilisateurs à travers différents canaux.

**Structure**:
- `day` : La date de la visite, avec le temps tronqué au jour.
- `user_id` : Identifiant unique de l'utilisateur.
- `instance` : Instance de l'application concernée par la visite.
- `domain` : Domaine associé à l'instance de l'application.
- `visits_count` : Nombre total de visites pour la journée.
- `web_visits_count` : Nombre de visites via un navigateur web (identifié par `Mozilla%`).
- `mobile_visits_count` : Nombre de visites depuis des applications mobiles, y compris différentes versions et plateformes (Android, iOS).
- `other_visits_count` : Nombre de visites qui ne correspondent pas aux critères web ou mobile.

**Indexes**:
- Indexes sur `user_id`, `day`, `instance`, et `domain` pour optimiser les requêtes basées sur ces champs.
- Indexes sur `visits_count`, `web_visits_count`, `mobile_visits_count`, et `other_visits_count` pour améliorer les performances des requêtes analysant les volumes de visites.

**Processus de Rafraîchissement**:
- La vue matérialisée doit être rafraîchie régulièrement pour garantir que les données restent actuelles. La commande `REFRESH MATERIALIZED VIEW user_daily_visits_agg_120d;` est utilisée pour mettre à jour les données de la vue en fonction des visites les plus récentes.

**Utilisation**:
- Cette vue matérialisée est cruciale pour l'analyse de l'engagement des utilisateurs, offrant des insights sur les préférences de navigation et l'utilisation de l'application à travers différents appareils et navigateurs.
- Les données agrégées aident à identifier les tendances de l'engagement utilisateur sur une période étendue, facilitant la prise de décision stratégique pour l'amélioration de l'application.


