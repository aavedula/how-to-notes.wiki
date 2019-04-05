[[ Back | Joins, includes, preloads, etc. ]]

### Rail command
```
  Member.
    preload(:population).
    joins(:population).
    where(populations: { kind: 2 } ).
    pluck(:population_id)
```
### SQL Query
```
  (0.7ms)  
  SELECT "members"."population_id"
  FROM "members"
  INNER JOIN "populations"
  ON "populations"."id" = "members"."population_id"
  WHERE "populations"."kind" = $1 

 [["kind", 2]]
 ["B000CDC7O2",
  "B000CDC7O2",
  "B0000VG5MG",
  "B000A70EOU",
  "B000A70EOU",
  "B00067Q8TY",
  "B000Q71WNG",
  "B000NKUUKW",
  "B000NKUUKW",
  "B000662QI2"]
```
### Return value
