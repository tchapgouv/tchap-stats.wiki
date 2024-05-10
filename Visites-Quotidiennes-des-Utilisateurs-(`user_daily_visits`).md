### Visites Quotidiennes des Utilisateurs (`user_daily_visits`)
Accessible ici dans metabase [ici](https://stats.tchap.incubateur.net/question#eyJkYXRhc2V0X3F1ZXJ5Ijp7ImRhdGFiYXNlIjoyLCJxdWVyeSI6eyJzb3VyY2UtdGFibGUiOjl9LCJ0eXBlIjoicXVlcnkifSwiZGlzcGxheSI6InRhYmxlIiwidmlzdWFsaXphdGlvbl9zZXR0aW5ncyI6e319)

**Description**: Cette table enregistre les visites quotidiennes des utilisateurs par appareil, fournissant des informations détaillées sur l'interaction des utilisateurs avec l'application. Elle est essentielle pour comprendre les modèles d'utilisation, la répartition des visites par appareil, et l'activité globale des utilisateurs sur différentes instances et domaines.

**Colonnes Principales**:
- `user_id` (VARCHAR) : Identifiant unique de l'utilisateur visitant l'application.
- `device_id` (VARCHAR) : Identifiant unique de l'appareil utilisé pour la visite.
- `visit_ts` (timestamp with time zone) : Horodatage de la visite, incluant le fuseau horaire.
- `user_agent` (VARCHAR) : Chaîne identifiant le navigateur ou l'appareil utilisé pour la visite.
- `instance` (VARCHAR) : Instance de l'application visitée.
- `domain` (VARCHAR) : Domaine associé à l'instance visitée.





