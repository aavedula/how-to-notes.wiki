[[Back | Home]]

```
git remote add connect-integration-test-2 git@beta.aptible.com:integration-test/connect-integration-test-2.git

bin/deploy connect-integration-test-2 add_sponsor_health_alliance_plan --force
aptible ssh --app=connect-integration-test-2

aptible ssh --app=connect-integration-test-2
```