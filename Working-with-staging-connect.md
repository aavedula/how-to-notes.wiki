- Logging into staging
  - Use aptible login
```
aptible login
aptible ssh --app=connect-staging
```
  - Inside the shell, you can run `rails c` or `rake`, etc.

- Running a local rails server against the staging db
  - Make a connection to the staging db
```
aptible db:tunnel
```
  - Add the data base information to `config/database.yml` in one of the
following ways.
    - Use the db name
```
aptible db:list
```
    - Use the db url 
```
aptible db:url <db_name>
```
