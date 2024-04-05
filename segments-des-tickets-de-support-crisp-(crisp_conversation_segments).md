Accessible ici dans metabase [ici](https://stats.tchap.incubateur.net/question#eyJkYXRhc2V0X3F1ZXJ5Ijp7ImRhdGFiYXNlIjoyLCJxdWVyeSI6eyJzb3VyY2UtdGFibGUiOjI2fSwidHlwZSI6InF1ZXJ5In0sImRpc3BsYXkiOiJ0YWJsZSIsInZpc3VhbGl6YXRpb25fc2V0dGluZ3MiOnt9fQ==)

Example d'utilisation : https://stats.tchap.incubateur.net/dashboard/29-support-chiffrement

### Segments de Conversation Crisp (`crisp_conversation_segments`)

**Description**: Cette table stocke les segments des tickets de support générés via la plateforme de messagerie Crisp. Elle suit le cycle de vie et la catégorisation de chaque demande de support, incluant les moments de création et de dernière mise à jour.

**Clé Primaire**: Combinée (`session_id`, `segment`) grâce à un index unique.

**Colonnes Principales**:
- `session_id` (VARCHAR) : L'identifiant unique d'une session de ticket de support. Non nul.
- `state` (VARCHAR) : Représente l'état actuel du ticket. Non nul.
- `segment` (VARCHAR) : La catégorie ou le segment auquel appartient le ticket.
- `created_at` (timestamp) : Horodatage de la création du segment du ticket. Non nul.
- `updated_at` (timestamp) : Horodatage de la dernière mise à jour du segment du ticket. Non nul.

**Indexes**:
- `unique_crisp_conversation_segments_idx` sur (`session_id`, `segment`) pour garantir l'unicité.
- `crisp_conversation_segments_idx` sur (`session_id`) pour accélérer les requêtes par session.
- `crisp_conversation_segment_idx` sur (`segment`) pour faciliter les recherches par segment.
- `crisp_conversation_state_idx` sur (`state`) pour optimiser les requêtes par état.
- `crisp_created_at_idx` sur (`created_at`) pour améliorer les performances des requêtes basées sur la date de création.

**Processus d'Insertion de Données**:
Des données sont insérées dans `crisp_conversation_segments` à partir d'un fichier CSV. Si des données existent déjà pour un `session_id` et `segment` spécifiques, le champ `state` et `updated_at` sont mis à jour. Cela assure que les informations restent actuelles sans créer de doublons.

**Notes d'Utilisation**:
- Cette table est essentielle pour analyser les flux de tickets de support et la catégorisation des segments au fil du temps.
- Les indexes ont été créés pour optimiser les performances des requêtes courantes, assurant ainsi une récupération rapide et efficace des données.


![Capture d’écran 2023-12-08 à 15 24 36](https://github.com/tchapgouv/tchap-stats/assets/4077729/df6b623d-d33e-4afb-92a6-074e464e3473)
