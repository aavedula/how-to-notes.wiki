[[ Back | Joins, includes, preloads, etc. ]]
### Rails command
```
Member.joins(:population)
```

### SQL Query
```
  Member Load (2.0ms)
  SELECT "members".*
  FROM "members"
  INNER JOIN "populations"
  ON "populations"."id" = "members"."population_id"
```

### Return value

  Returns Member records
