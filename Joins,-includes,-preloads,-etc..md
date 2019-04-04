## Includes (Eager loading)

[[ Includes and references association ]]

1 Query, Loads populations, returns Member records

[[ Includes association ]]

2 Queries, Loads populations, returns Member records

[[ Back | Joins, includes, preloads, etc. ]]

[[ Includes association and references table ]]

2 Queries, Loads populations, returns Members



### References table with no includes (1 Query, returns Members, no populations)

* Rails command
```
  Member.references(:population)
```
* SQL query
```
  Member Load (0.4ms)
    SELECT "members".* FROM "members"
```
* Return value

  Member records