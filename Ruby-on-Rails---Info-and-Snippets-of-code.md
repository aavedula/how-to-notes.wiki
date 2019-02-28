[[Back|Home]]

## [[ Sidekiq Worker classes ]]

In addition, I wanted to highlight a few things about the Sidekiq Worker
classes. These classes are specifically intended for use when we want to
enqueue some work and let it run in the background. Things like the import
jobs for each of MDS assessments, or patient matching. In this case, you
just need to do some work, so a PORO ("plain old Ruby object") would be fine.

One last thing, if you were using a Sidekiq worker, you'd want to call
DeleteMDSAssessmentsWithNoExternalIdWorker.perform_later which enqueues the
job, rather than running it directly. Later when sidekiq processes the job,
it will call the perform method, but you should almost never (with the
possible exception of in test code) run the perform method manually.

## [[ SQL snippets ]]

This one allows you to match any element in an array.  
```
    sql_query = <<-EOQ
SELECT loas.start_event_id
FROM hrcp_ed_visits, loas, hospital_referred_care_periods
WHERE hrcp_ed_visits.primary_source_type = '#{Loa.name}'
AND hrcp_ed_visits.primary_source_id = loas.id
AND hrcp_ed_visits.hospital_referred_care_period_id = hospital_referred_care_periods.id
AND hospital_referred_care_periods.hospital_id = '#{hospital.id}'
AND loas.start_at > '#{interval.first}'
AND loas.start_at <= '#{interval.last}'
AND loas.start_event_id <> ANY('{#{event_ids}}'::int[])
    EOQ
    
    HrcpEdVisit.loa.find_by_sql(sql_query)
```

[[ Subqueries and using an 'or' ]]
