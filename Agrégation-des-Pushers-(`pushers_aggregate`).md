### Agrégation des Pushers (`pushers_aggregate`)
Accessible ici dans metabase [ici](https://stats.tchap.incubateur.net/question#eyJkYXRhc2V0X3F1ZXJ5Ijp7ImRhdGFiYXNlIjoyLCJxdWVyeSI6eyJzb3VyY2UtdGFibGUiOjI0fSwidHlwZSI6InF1ZXJ5In0sImRpc3BsYXkiOiJ0YWJsZSIsInZpc3VhbGl6YXRpb25fc2V0dGluZ3MiOnt9fQ==)

**Description**: Cette table stocke des informations agrégées sur les configurations des pushers (mécanismes de notifications push) utilisés par les applications. Elle inclut des données sur les dispositifs des utilisateurs, les applications concernées, et l'état (activé/désactivé) des pushers, permettant une analyse détaillée de l'utilisation des notifications push à travers différentes instances et domaines.

**Clé Primaire**: La documentation ne spécifie pas directement une clé primaire. Pour une gestion efficace des données, une clé primaire composite pourrait être envisagée, incorporant `user_name`, `device_id`, et `app_id` pour garantir l'unicité des configurations des pushers.

**Colonnes Principales**:
- `user_name` (VARCHAR) : Nom de l'utilisateur associé au pusher.
- `device_id` (VARCHAR) : Identifiant du dispositif sur lequel le pusher est enregistré.
- `app_id` (VARCHAR) : Identifiant de l'application utilisant le pusher.
- `kind` (VARCHAR) : Type du pusher (par exemple, email, SMS, notification d'application).
- `is_enabled` (BOOLEAN) : Indique si le pusher est activé ou non.
- `instance` (VARCHAR) : Instance de l'application concernée par le pusher.
- `domain` (VARCHAR) : Domaine associé à l'instance de l'application.

**Processus d'Insertion de Données**:
Les données sont importées dans `pushers_aggregate` à partir d'un fichier CSV. Ce processus est conçu pour ignorer les entrées déjà présentes dans la base de données, assurant que seules les nouvelles configurations de pushers soient ajoutées.

- Un tableau temporaire `pushers_aggregate_temp` est utilisé pour importer initialement les données depuis le fichier CSV.
- L'ordre des champs dans le fichier CSV doit correspondre à : `user_name`, `device_id`, `app_id`, `kind`, `is_enabled`, `instance`, `domain`. Des changements dans cet ordre nécessiteraient une adaptation de la commande d'importation.
- La commande `INSERT INTO` est configurée pour exclure l'insertion d'entrées qui résulteraient en des doublons dans la table `pushers_aggregate`, garantissant ainsi l'intégrité des données sans introduire de redondances.

**Notes d'Utilisation**:
- Cette table offre une vue d'ensemble cruciale sur l'état et la distribution des mécanismes de notifications push, supportant des analyses sur l'engagement des utilisateurs et l'efficacité des différentes méthodes de notification.
- Assurez-vous que le fichier CSV est correctement formaté et aligné avec les types de données attendus par la table pour éviter les erreurs lors de l'importation.

