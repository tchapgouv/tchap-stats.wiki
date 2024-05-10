### Agrégation des Abonnements (`subscriptions_aggregate`)

Accessible ici dans metabase [ici](https://stats.tchap.incubateur.net/question#eyJkYXRhc2V0X3F1ZXJ5Ijp7ImRhdGFiYXNlIjoyLCJxdWVyeSI6eyJzb3VyY2UtdGFibGUiOjh9LCJ0eXBlIjoicXVlcnkifSwiZGlzcGxheSI6InRhYmxlIiwidmlzdWFsaXphdGlvbl9zZXR0aW5ncyI6e319)


**Description**: Cette table compile des données agrégées sur les abonnements, offrant une vue d'ensemble de l'activité d'abonnement dans l'application par heure, domaine, et instance. Elle permet d'analyser les tendances des abonnements, d'identifier les pics d'activité d'abonnement, et de comprendre la distribution des abonnements à travers les différents domaines et instances.



**Colonnes Principales**:
- `subscriptions` (INTEGER) : Le nombre d'abonnements enregistrés pour l'heure spécifiée.
- `domain` (VARCHAR) : Le domaine concerné par les données d'abonnement.
- `hour` (timestamp with time zone) : L'heure précise à laquelle les données d'abonnement ont été agrégées, incluant le fuseau horaire.
- `instance` (VARCHAR) : L'instance de l'application pour laquelle les données d'abonnement sont rapportées.





