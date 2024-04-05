### Agrégation des Abonnements (`subscriptions_aggregate`)

Accessible ici dans metabase [ici](https://stats.tchap.incubateur.net/question#eyJkYXRhc2V0X3F1ZXJ5Ijp7ImRhdGFiYXNlIjoyLCJxdWVyeSI6eyJzb3VyY2UtdGFibGUiOjh9LCJ0eXBlIjoicXVlcnkifSwiZGlzcGxheSI6InRhYmxlIiwidmlzdWFsaXphdGlvbl9zZXR0aW5ncyI6e319)


**Description**: Cette table compile des données agrégées sur les abonnements, offrant une vue d'ensemble de l'activité d'abonnement dans l'application par heure, domaine, et instance. Elle permet d'analyser les tendances des abonnements, d'identifier les pics d'activité d'abonnement, et de comprendre la distribution des abonnements à travers les différents domaines et instances.

**Clé Primaire**: La clé primaire n'est pas explicitement définie dans la documentation fournie. Pour une table de ce type, une clé primaire composite basée sur `domain`, `hour`, et `instance` pourrait être envisagée pour garantir l'unicité des enregistrements.

**Colonnes Principales**:
- `subscriptions` (INTEGER) : Le nombre d'abonnements enregistrés pour l'heure spécifiée.
- `domain` (VARCHAR) : Le domaine concerné par les données d'abonnement.
- `hour` (timestamp with time zone) : L'heure précise à laquelle les données d'abonnement ont été agrégées, incluant le fuseau horaire.
- `instance` (VARCHAR) : L'instance de l'application pour laquelle les données d'abonnement sont rapportées.

**Processus d'Insertion de Données**:
Les données sur les abonnements sont insérées à partir d'un fichier CSV. Afin d'éviter la redondance des données déjà présentes, le processus d'insertion exclut automatiquement les entrées qui causeraient un conflit, assurant que seules les nouvelles informations sur les abonnements soient ajoutées.

- Un tableau temporaire `subscriptions_aggregate_temp` est créé pour l'import initial des données depuis le fichier CSV.
- Les champs du fichier CSV doivent être organisés dans l'ordre suivant : `subscriptions`, `domain`, `hour`, `instance`. Des modifications de cet ordre nécessiteraient des ajustements correspondants dans la commande d'importation.
- L'instruction `INSERT INTO` est configurée pour omettre l'insertion d'entrées qui causeraient un doublon dans la table `subscriptions_aggregate`, permettant ainsi de maintenir la table à jour sans introduire de duplicatas.

**Notes d'Utilisation**:
- Cette approche garantit l'intégrité des données agrégées sur les abonnements, en évitant les incohérences dues à la duplication.
- Il est crucial de s'assurer que le fichier CSV est correctement formaté et que les données correspondent aux types attendus par la table pour éviter les erreurs d'importation.
