[[Back | Ruby on Rails - Info and Snippets of code]]

## Includes (Eager loading)

[[ Includes and references association ]]

* 1 Query, Loads populations, returns Member records

[[ Includes association ]]

* 2 Queries, Loads populations, returns Member records

[[ Includes association and references table ]]

* 2 Queries, Loads populations, returns Members

[[ References table with no includes ]]

* 1 Query, returns Members, no populations

[[ Back | Joins, includes, preloads, etc. ]]

## Joins (Lazy loading)

[[ Joins ]]
* 1 Query, returns Members, no populations

## Preload

[[ Joins with preload ]]
* 2 Queries, Loads populations, returns Members

[[ Preload only ]]
* 2 Independent queries (no join), Loads populations, returns Members
