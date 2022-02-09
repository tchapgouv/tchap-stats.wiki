Welcome to the tchap-stats wiki!

# Work in Progress : pushing stats to s3 in csv, fetching them in scalingo machine, inserting them in scalingo DB

Dans le bucket il y aura :
 - un fichier par jour, avec la date dans le nom de fichier
 - un fichier "latest" pour le dernier jour (qui sera en double du coup) pour fetcher facilement

Tables à créer :
 - subscriptions_aggregate
 - events_aggregate

Champs pour subscriptions_aggregate :
 - names : subscriptions, domain, hour, instance
 - types : integer, varchar (texte), timestamp postgres (donc date + heure en texte, genre YYYY-MM-DD hh:mm), varchar (texte)

Test : Cette commande doit marcher sur la table créée :
```
CREATE OR REPLACE VIEW {{ external_stats_schema }}.subscriptions_aggregate AS
SELECT COUNT(u.name) as subscriptions, regexp_replace(u.name, '^.+-():.*$', '\1') as domain, u.creation_ts as hour, u.instance
FROM {{ internal_stats_schema }}.users_by_instance u
GROUP BY domain, hour, instance
ORDER BY hour ASC;
```

 - TODO : contraintes sur la table ?
 - TODO : champs pour events_aggregate
 - TODO : csv d'exemple avec seulement qq lignes, pour developper le script