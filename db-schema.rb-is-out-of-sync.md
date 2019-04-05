[[Back | Ruby on Rails - Info and Snippets of code]]

When you get strange merge conflicts or find that things have changed in the db/schema.rb that you didn't change, do the following:

```
rake db:drop
rake db:create
rake db:setup
rake db:migrate
```