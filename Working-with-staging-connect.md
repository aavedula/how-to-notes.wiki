### Logging into staging
- Use aptible login
```
aptible login
aptible ssh --app=connect-staging
```
- Inside the shell, you can run `rails c` or `rake`, etc.

### Running a local rails server against the staging db
- Make a connection to the staging db
```
aptible db:tunnel
```
- Add the data base information to `config/database.yml` using either db name or url
```
aptible db:list
aptible db:url <db_name>
```
