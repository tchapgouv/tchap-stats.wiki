# Welcome to the tchap-stats wiki!

## **Données Brutes**

Viennent des exports des base de données de Tchap

[user_daily_visits ](https://github.com/tchapgouv/tchap-stats/wiki/Visites-Quotidiennes-des-Utilisateurs-(%60user_daily_visits%60)): données globales de toutes les visites des utilisateurs avec leur type d'appareil. aggrégé par jour. 68 milliard de lignes

[subscriptions_aggregate :](https://github.com/tchapgouv/tchap-stats/wiki/Agrégation-des-Abonnements-(%60subscriptions_aggregate%60)) données des nouvelles inscriptions

[events_aggregate : ](https://github.com/tchapgouv/tchap-stats/wiki/Agrégation-des-Événements-(%60events_aggregate%60))données des événements matrix

[crisp_conversation_segments :](https://github.com/tchapgouv/tchap-stats/wiki/segments-des-tickets-de-support-crisp-(crisp_conversation_segments)) TODO

[account_data_aggregate :](https://github.com/tchapgouv/tchap-stats/wiki/Données-Aggrégées-des-Comptes-(%60account_data_aggregate%60)) TODO


## **Vues Matérialisées (materialized view)**
Construites à partir des vues de données brutes. Elles permettent d'aggréger les données selon une ou deux dimensions ce qui accèlere le temps de traitement lors de la création des dashboard.

[pushers_aggregate :](https://github.com/tchapgouv/tchap-stats/wiki/Agrégation-des-Pushers-(%60pushers_aggregate%60))

[user_daily_visits_agg_120d](https://github.com/tchapgouv/tchap-stats/wiki/Agrégation-des-Visites-Quotidiennes-des-Utilisateurs-sur-120-Jours-(%60user_daily_visits_agg_120d))

[user_daily_visits_agg_1y](https://github.com/tchapgouv/tchap-stats/wiki/Agrégation-Annuelle-des-Visites-Quotidiennes-des-Utilisateurs-(%60user_daily_visits_agg_1y))

[user_daily_visits_agg_30d](https://github.com/tchapgouv/tchap-stats/wiki/Agrégation-des-Visites-Quotidiennes-des-Utilisateurs-sur-30-Jours-(%60user_daily_visits_agg_30d%60))

[user_daily_visits_by_month_1y](https://github.com/tchapgouv/tchap-stats/wiki/Visites-Quotidiennes-des-Utilisateurs-par-Mois-sur-1-An-(%60user_daily_visits_by_month_1y%60))

[retention_12_months_binary_varchar](https://github.com/tchapgouv/tchap-stats/wiki/Retention-over-12-Months-(%60retention_12_months_binary_varchar%60)) 

[retention_3_months_by_month_binary_varchar](https://github.com/tchapgouv/tchap-stats/wiki/Rétention-Mensuelle-sur-3-Mois-(%60retention_3_months_by_month_binary_varchar%60))

[retention_last_activity_per_month](https://github.com/tchapgouv/tchap-stats/wiki/Activité-Dernière-par-Mois-(%60retention_last_activity_per_month%60)) 

[retention_user_activity_12_months`](https://github.com/tchapgouv/tchap-stats/wiki/Activité-des-Utilisateurs-sur-12-Mois-(%60retention_user_activity_12_months%60))



[pg_stat_statements_info](https://github.com/tchapgouv/tchap-stats/wiki/Informations-sur-les-Statistiques-des-Déclarations-PostgreSQL-(%60pg_stat_statements_info%60))

[pg_stat_statements](https://github.com/tchapgouv/tchap-stats/wiki/Statistiques-des-Déclarations-PostgreSQL-(%60pg_stat_statements%60))


## **Deprecated**

daily_unique_user_count : (deprecated, too long to update) vue aggrégées par jour des utilisateurs actifs par leur type d'appareil

monthly_unique_user_count : (deprecated, too long to update) vue aggrégées par mois des utilisateurs actifs par leur type d'appareil

unique_user_daily_count_30d : //TODO

user_monthly_visits : (deprecated, too long to update) use instead user_daily_visits_by_month_1y

[user_visit_summary](https://github.com/tchapgouv/tchap-stats/wiki/Résumé-des-Visites-Utilisateurs-(%60user_visit_summary%60))
