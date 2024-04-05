### Agrégation Annuelle des Visites Quotidiennes des Utilisateurs (`user_daily_visits_agg_1y`)
Accessible ici dans metabase [ici](https://stats.tchap.incubateur.net/question#eyJkYXRhc2V0X3F1ZXJ5Ijp7ImRhdGFiYXNlIjoyLCJxdWVyeSI6eyJzb3VyY2UtdGFibGUiOjIxfSwidHlwZSI6InF1ZXJ5In0sImRpc3BsYXkiOiJ0YWJsZSIsInZpc3VhbGl6YXRpb25fc2V0dGluZ3MiOnt9fQ==)

**Description**: Cette vue matérialisée agrège les données sur les visites quotidiennes des utilisateurs par jour, sur une année complète. Elle segmente les visites en catégories telles que les visites web, mobiles, et autres, basées sur le `user_agent`, offrant une analyse longitudinale détaillée de l'engagement des utilisateurs.

**Structure**:
- `day`: La date de la visite, tronquée au jour le plus proche.
- `user_id`: Identifiant unique de l'utilisateur.
- `instance`: Instance de l'application visitée par l'utilisateur.
- `domain`: Domaine associé à l'instance visitée.
- `visits_count`: Nombre total de visites enregistrées pour chaque jour.
- `web_visits_count`: Nombre de visites effectuées via un navigateur web.
- `mobile_visits_count`: Nombre de visites depuis des appareils mobiles, identifiés par une série de `user_agent` spécifiques.
- `other_visits_count`: Nombre de visites qui ne rentrent dans aucune des catégories précédentes.

**Indexes**:
- Index sur `user_id`, `day`, `instance`, et `domain` pour optimiser les requêtes filtrant par ces attributs.
- Index sur `visits_count`, `web_visits_count`, `mobile_visits_count`, et `other_visits_count` pour accélérer les analyses basées sur le volume de visites.

**Rafraîchissement de la Vue**:
- La vue doit être rafraîchie périodiquement avec la commande `REFRESH MATERIALIZED VIEW user_daily_visits_agg_1y;` pour inclure les données les plus récentes. Cela est crucial pour maintenir l'exactitude de l'analyse de l'engagement des utilisateurs sur une base annuelle.

**Utilisation et Analyse**:
- Cette vue matérialisée est essentielle pour suivre les tendances de l'engagement des utilisateurs sur le long terme, permettant aux analystes et aux équipes produit de comprendre comment les habitudes d'utilisation évoluent à travers les saisons ou en réponse à des changements de l'application.
- Les données peuvent être utilisées pour cibler des améliorations produit, ajuster les stratégies de marketing, ou simplement mesurer la croissance de l'engagement utilisateur au fil du temps.

