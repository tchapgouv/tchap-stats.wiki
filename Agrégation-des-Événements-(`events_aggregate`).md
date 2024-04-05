### Agrégation des Événements (`events_aggregate`)
Accessible ici dans metabase [ici](https://stats.tchap.incubateur.net/question#eyJkYXRhc2V0X3F1ZXJ5Ijp7ImRhdGFiYXNlIjoyLCJxdWVyeSI6eyJzb3VyY2UtdGFibGUiOjd9LCJ0eXBlIjoicXVlcnkifSwiZGlzcGxheSI6InRhYmxlIiwidmlzdWFsaXphdGlvbl9zZXR0aW5ncyI6e319)

**Description**: Cette table est destinée à stocker les données agrégées sur les événements survenus dans l'application, offrant une vue d'ensemble de l'activité dans différents domaines et instances par heure. Elle est cruciale pour analyser les tendances des événements, les pics d'activité, et la répartition des types d'événements.

**Clé Primaire**: Définie par la combinaison des colonnes pour garantir l'unicité de chaque enregistrement. La structure exacte de la clé primaire doit être confirmée selon la conception de la table.

**Colonnes Principales**:
- `events` (INTEGER) : Le nombre d'événements survenus.
- `domain` (VARCHAR) : Le domaine dans lequel les événements se sont produits.
- `hour` (timestamp with time zone) : L'heure précise à laquelle les événements ont été agrégés.
- `instance` (VARCHAR) : L'instance de l'application concernée par les événements.
- `type` (VARCHAR) : Le type d'événement agrégé.

**Processus d'Insertion de Données**:
Des données sont régulièrement insérées dans `events_aggregate` à partir d'un fichier CSV. Ce processus est conçu pour ignorer les entrées qui sont déjà présentes dans la base de données, évitant ainsi les doublons et garantissant que seules les nouvelles données sont ajoutées.

- Un tableau temporaire `events_aggregate_temp` est utilisé pour l'importation des données depuis le fichier CSV, facilitant l'insertion en masse.
- Les champs du fichier CSV doivent être dans l'ordre suivant : `events`, `type`, `domain`, `hour`, `instance`. Tout changement dans l'ordre des champs nécessite une adaptation correspondante dans la commande d'importation.
- La commande `INSERT INTO` est configurée pour ignorer les conflits, ce qui signifie que si un enregistrement tentant d'être inséré existe déjà dans la table principale, l'insertion de cet enregistrement spécifique est ignorée.

**Notes d'Utilisation**:
- Cette méthode d'insertion assure que la table reste à jour avec les données les plus récentes sans risque de duplication.
- Il est important de veiller à ce que les données du fichier CSV soient correctement formatées et alignées avec les types de données attendus par la table pour éviter les erreurs d'importation.

