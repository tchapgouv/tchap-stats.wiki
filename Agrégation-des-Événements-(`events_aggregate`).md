### Agrégation des Événements (`events_aggregate`)
Accessible ici dans metabase [ici](https://stats.tchap.incubateur.net/question#eyJkYXRhc2V0X3F1ZXJ5Ijp7ImRhdGFiYXNlIjoyLCJxdWVyeSI6eyJzb3VyY2UtdGFibGUiOjd9LCJ0eXBlIjoicXVlcnkifSwiZGlzcGxheSI6InRhYmxlIiwidmlzdWFsaXphdGlvbl9zZXR0aW5ncyI6e319)

**Description**: Cette table est destinée à stocker les données agrégées sur les événements survenus dans l'application, offrant une vue d'ensemble de l'activité dans différents domaines et instances par heure. Elle est cruciale pour analyser les tendances des événements, les pics d'activité, et la répartition des types d'événements.

**Colonnes Principales**:
- `events` (INTEGER) : Le nombre d'événements survenus.
- `domain` (VARCHAR) : Le domaine dans lequel les événements se sont produits.
- `hour` (timestamp with time zone) : L'heure précise à laquelle les événements ont été agrégés.
- `instance` (VARCHAR) : L'instance de l'application concernée par les événements.
- `type` (VARCHAR) : Le type d'événement agrégé.





