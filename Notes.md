# Setup

## MySQL to PostgresSQL data migration

```sh
# install [pgloader](http://pgloader.readthedocs.io/en/latest/)
brew install pgloader

# create the pg db
rake db:create

# migrate the local mysql db to local 
pgloader  mysql://root@localhost/portfolio_development postgresql:///portfolio18_development
```
```sql
-- undo the schema namespacing
psql> alter schema public rename to original_public;
psql> alter schema portfolio_development rename to public;
```