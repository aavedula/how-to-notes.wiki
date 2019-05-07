### Logging into staging
- Use aptible login
```
aptible login
aptible ssh --app=connect-staging
```
- Inside the shell, you can run `rails c` or `rake`, etc.

### Running a local rails server or psql against the staging db

Find the url for the staging db
```
aptible db:list
aptible db:tunnel <latest staging db>
```
Get the url
```
aptible db:url <db_name>
```
#### For rails
Add the data base information to `config/database.yml` using the url

#### For sql, run
``` 
psql <url>
```

### Killing long queries
List the currently running queries and their associated PID (the first column)
 
```bundle exec rails pg:active_queries```

Stop the query 

```bundle exec rails pg:kill_pids[12345]```