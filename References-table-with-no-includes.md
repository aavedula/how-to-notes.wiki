[[ Back | Joins, includes, preloads, etc. ]]

### Rails command
```
  Member.references(:population)
```
### SQL query
```
  Member Load (0.4ms)
    SELECT "members".* FROM "members"
```
### Return value

  Member records