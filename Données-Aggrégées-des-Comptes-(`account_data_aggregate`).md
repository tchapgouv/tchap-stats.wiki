### Données Aggrégées des Comptes (`account_data_aggregate`)
Accessible ici dans metabase [ici](https://stats.tchap.incubateur.net/question#eyJkYXRhc2V0X3F1ZXJ5Ijp7ImRhdGFiYXNlIjoyLCJxdWVyeSI6eyJzb3VyY2UtdGFibGUiOjI1fSwidHlwZSI6InF1ZXJ5In0sImRpc3BsYXkiOiJ0YWJsZSIsInZpc3VhbGl6YXRpb25fc2V0dGluZ3MiOnt9fQ==)

Example d'utilisation : 

**Description**: Cette table conserve les données aggrégées des comptes utilisateurs. Elle est conçue pour stocker divers types de données liées aux comptes, telles que les préférences de l'utilisateur, les configurations, et d'autres informations spécifiques au compte qui peuvent être utilisées à travers différentes instances.


**Colonnes Principales**:
- `user_id` (VARCHAR) : L'identifiant unique de l'utilisateur. 
- `account_data_type` (VARCHAR) : Le type de données de compte stocké.
- `content` (VARCHAR) : Le contenu ou la valeur des données de compte.
- `instance` (VARCHAR) : L'instance sur laquelle les données de compte sont appliquées.
- `domain` (VARCHAR) : Le domaine associé à l'instance et aux données de l'utilisateur.



