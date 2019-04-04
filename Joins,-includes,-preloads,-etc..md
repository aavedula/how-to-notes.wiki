# Rails queries

## Includes (Eager loading)

[[ Includes and references association (1 Query, Loads populations, returns Members)]]

### Includes association (2 Queries, Loads populations, returns Members)

* Rails command
```
  Member.includes(:population)
```

* SQL query
```
  Member Load (0.5ms)
    SELECT "members".* FROM "members"

  Population Load (0.4ms)
    SELECT "populations".*
    FROM "populations"
    WHERE "populations"."id" IN ($1, $2, $3, $4, $5, $6, $7)
    [["id", "B000NKUUKW"],
     ["id", "B000CDC7O2"],
     ["id", "B0000VG5MG"],
     ["id", "B000A70EOU"],
     ["id", "B000Q71WNG"],
     ["id", "B00067Q8TY"],
     ["id", "B000662QI2"]]
```
* Return value

  Loads populations, returns Member records

### Includes association and references table (2 Queries, Loads populations, returns Members)

* Rails command
```
  Member.includes(:population).references(:members)
```
* SQL query
```
  Member Load (0.6ms)
    SELECT "members".* FROM "members"
  Population Load (1.7ms)
    SELECT "populations".*
    FROM "populations"
    WHERE "populations"."id" IN ($1, $2, $3, $4, $5, $6, $7)
    [["id", "B000NKUUKW"],
     ["id", "B000CDC7O2"],
     ["id", "B0000VG5MG"],
     ["id", "B000A70EOU"],
     ["id", "B000Q71WNG"],
     ["id", "B00067Q8TY"],
     ["id", "B000662QI2"]]
```
* Return value

  Loads populations, returns Member records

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