### Logging into staging
- Use aptible login
```
aptible login
aptible ssh --app=connect-staging
```
- Inside the shell, you can run `rails c` or `rake`, etc.

### Running a local rails server against the staging db



- Find the url for the staging db
```
aptible db:list
aptible db:tunnel <latest staging db>
```
- Add the data base information to `config/database.yml` using the url

- Not sure what this is for:
```
aptible db:url <db_name>
```