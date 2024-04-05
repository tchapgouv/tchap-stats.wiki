### Visites Quotidiennes des Utilisateurs (`user_daily_visits`)
Accessible ici dans metabase [ici](https://stats.tchap.incubateur.net/question#eyJkYXRhc2V0X3F1ZXJ5Ijp7ImRhdGFiYXNlIjoyLCJxdWVyeSI6eyJzb3VyY2UtdGFibGUiOjl9LCJ0eXBlIjoicXVlcnkifSwiZGlzcGxheSI6InRhYmxlIiwidmlzdWFsaXphdGlvbl9zZXR0aW5ncyI6e319)

**Description**: Cette table enregistre les visites quotidiennes des utilisateurs par appareil, fournissant des informations détaillées sur l'interaction des utilisateurs avec l'application. Elle est essentielle pour comprendre les modèles d'utilisation, la répartition des visites par appareil, et l'activité globale des utilisateurs sur différentes instances et domaines.

**Clé Primaire**: La documentation ne précise pas explicitement la clé primaire. Habituellement, pour ce type de données, une combinaison de `user_id`, `device_id`, et `visit_ts` pourrait servir de clé primaire composite pour assurer l'unicité des entrées.

**Colonnes Principales**:
- `user_id` (VARCHAR) : Identifiant unique de l'utilisateur visitant l'application.
- `device_id` (VARCHAR) : Identifiant unique de l'appareil utilisé pour la visite.
- `visit_ts` (timestamp with time zone) : Horodatage de la visite, incluant le fuseau horaire.
- `user_agent` (VARCHAR) : Chaîne identifiant le navigateur ou l'appareil utilisé pour la visite.
- `instance` (VARCHAR) : Instance de l'application visitée.
- `domain` (VARCHAR) : Domaine associé à l'instance visitée.

**Processus d'Insertion de Données**:
Les données sur les visites quotidiennes des utilisateurs sont insérées à partir d'un fichier CSV. Pour éviter la duplication des données déjà présentes, le processus d'insertion ignore les entrées qui entraîneraient un conflit, assurant ainsi que seules les nouvelles visites sont enregistrées.

- Un tableau temporaire `user_daily_visits_temp` est créé pour l'importation initiale des données du fichier CSV.
- L'ordre des champs dans le fichier CSV doit correspondre à : `user_id`, `device_id`, `visit_ts`, `user_agent`, `instance`, `domain`. Tout changement dans cet ordre nécessiterait une mise à jour de la commande d'importation.
- La commande `INSERT INTO` est conçue pour ignorer les tentatives d'insertion d'entrées qui existent déjà dans la table `user_daily_visits`, évitant ainsi les duplications.

**Notes d'Utilisation**:
- Cette table joue un rôle clé dans l'analyse des comportements des utilisateurs et l'optimisation de l'expérience utilisateur en fonction des appareils et des instances.
- Veillez à ce que les données importées soient précises et formatées correctement pour maintenir l'intégrité des données de la table.




## Vues aggrégées

### user_daily_visits_agg_XXX

