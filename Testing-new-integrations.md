[[Back | Home]]

## Accessing careport-sftp
```
aptible db:tunnel careport-sftp

sftp sftp://aptible:_7nlHsFdNIUJJSxaxpTY1WT1aQCY9Xms@localhost.aptible.in:64990
```

## Updating the populations from Buckbeak

`
POPULATION_REPO_BRANCH=your-buckbeak-branch bundle exec rails populations:update_populations`

## Importing a CSV file
`bundle exec rails csv:roster_memberships_report[health-alliance-plan]`

### With a rake task

`integration_name="health-alliance-plan-roster" from_archive="NO" bundle exec rails csv:import_adts`

### From the console
`AdtRemoteImportWorker.new.perform('health-alliance-plan-roster', false, 1)
`

## Checking the import is working

### With a rake task

`bundle exec rails csv:roster_memberships_report[health-alliance-plan]`

### From the console

`Adt.where(integration_id:"health-alliance-plan-roster").count`

### Sidekiq queue

The user name is `jobs` and the password is found in the environment of the test environment.

```
https://connect-integration-test-2.careporthealth.com/admin/jobs/busy
```