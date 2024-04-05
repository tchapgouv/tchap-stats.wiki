Accessible ici dans metabase [ici](https://stats.tchap.incubateur.net/question#eyJkYXRhc2V0X3F1ZXJ5Ijp7ImRhdGFiYXNlIjoyLCJxdWVyeSI6eyJzb3VyY2UtdGFibGUiOjI2fSwidHlwZSI6InF1ZXJ5In0sImRpc3BsYXkiOiJ0YWJsZSIsInZpc3VhbGl6YXRpb25fc2V0dGluZ3MiOnt9fQ==)

Example d'utilisation : https://stats.tchap.incubateur.net/dashboard/29-support-chiffrement

**Description :** Cette table stocke les segments des tickets de support générés via la plateforme de messagerie Crisp. Elle suit le cycle de vie et la catégorisation de chaque demande de support, y compris les moments de création et de dernière mise à jour.

**Clé Primaire :** session_id

**Colonnes Principales :**

session_id : L'identifiant unique d'une session de ticket de support.
state : Représente l'état actuel du ticket.
segment : La catégorie ou le segment auquel appartient le ticket.
created_at : Horodatage de la création du segment du ticket.
updated_at : Horodatage de la dernière mise à jour du segment du ticket.


**Relations :** Cette table ne fait pas directement référence à d'autres tables par des clés étrangères.

**Notes d'Utilisation :**
Une ligne de cette table correspond à un segment d'un ticket.
Pour travailler sur les stats liés aux tickets, il faut utiliser l'instruction  "nombre de valeurs distinctes de"
Cette table est essentielle pour analyser les flux de tickets de support et la catégorisation des segments au fil du temps.
Utilisez les champs created_at et updated_at pour suivre la durée et les mises à jour des segments de tickets.

![Capture d’écran 2023-12-08 à 15 24 36](https://github.com/tchapgouv/tchap-stats/assets/4077729/df6b623d-d33e-4afb-92a6-074e464e3473)
