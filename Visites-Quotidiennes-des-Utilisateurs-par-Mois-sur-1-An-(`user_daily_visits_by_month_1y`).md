### Visites Quotidiennes des Utilisateurs par Mois sur 1 An (`user_daily_visits_by_month_1y`)

Metabase [ici](https://stats.tchap.incubateur.net/question/notebook#eyJkYXRhc2V0X3F1ZXJ5Ijp7ImRhdGFiYXNlIjoyLCJxdWVyeSI6eyJzb3VyY2UtdGFibGUiOjIwfSwidHlwZSI6InF1ZXJ5In0sImRpc3BsYXkiOiJ0YWJsZSIsInZpc3VhbGl6YXRpb25fc2V0dGluZ3MiOnt9fQ==)



**Description** : La table `user_daily_visits_by_month_1y` est conçue pour suivre les visites des utilisateurs sur une base mensuelle tout au long de l'année, offrant une perspective détaillée sur l'engagement des utilisateurs à travers différents appareils et plateformes.

**Colonnes** :
- `device_id` (VARCHAR) : Identifiant unique de l'appareil utilisé pour la visite.
- `month` (DATE) : Le mois de la visite, permettant une agrégation des données d'engagement sur une base mensuelle.
- `user_id` (VARCHAR) : Identifiant unique de l'utilisateur effectuant la visite.
- `instance` (VARCHAR) : Instance de l'application que l'utilisateur a visitée, utile pour distinguer les visites entre différentes parties ou versions de l'application.
- `domain` (VARCHAR) : Domaine associé à l'instance visitée, offrant des insights sur la répartition géographique ou organisationnelle des utilisateurs.
- `device_type` (VARCHAR) : Type de l'appareil (par exemple, mobile, tablette, ordinateur), fournissant une compréhension de la manière dont les utilisateurs accèdent à l'application.
- `platform` (VARCHAR) : Plateforme de l'appareil (par exemple, Android, iOS, Windows), permettant une analyse de l'engagement par écosystème technologique.



**Exemple de Requête** :
La requête SQL suivante extrait un grand volume de données pour une analyse globale :
```sql
SELECT
  "public"."user_daily_visits_by_month_1y"."device_id" AS "device_id",
  "public"."user_daily_visits_by_month_1y"."month" AS "month",
  "public"."user_daily_visits_by_month_1y"."user_id" AS "user_id",
  "public"."user_daily_visits_by_month_1y"."instance" AS "instance",
  "public"."user_daily_visits_by_month_1y"."domain" AS "domain",
  "public"."user_daily_visits_by_month_1y"."device_type" AS "device_type",
  "public"."user_daily_visits_by_month_1y"."platform" AS "platform"
FROM
  "public"."user_daily_visits_by_month_1y"
LIMIT
  1048575


