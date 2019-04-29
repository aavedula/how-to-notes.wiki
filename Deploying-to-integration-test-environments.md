[[Back | Home]]

## Deploying and logging in
```
git remote add connect-integration-test-2 git@beta.aptible.com:integration-test/connect-integration-test-2.git

bin/deploy connect-integration-test-2 <branch> --force

aptible ssh --app=connect-integration-test-2

```
