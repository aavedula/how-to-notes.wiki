## Notes about Connect

[[Data flow into the system]]
### Flow
* ADTController
* ADTIngestionService
* ADTAssignmentWorker
* ADTAssignmentService
* AssertionGenerationWorker
* AssertionGenerationService
* PatientMatchingWorker
  * PatientMatchingService
  * PatientMergingService
* PatientHistoryWorker


### MemberHistoryContext
- Create the assertion index first in order to create the event index.  There is no complete correspondence between assertions and events.

### PatientHistoryAssembly::MemberAssertionIndex
- Positive assertions are things that actually happened, e.g. admits and discharges.
- Negative assertions are things that negate a positive assertion, e.g. cancellations or mistakes.
- _AssertionCancellationSieve_: pairs up positive assertions and negative ones and keeps what is leftover. 

### PatientVisitBuilder
- When construct the _visit_list_, we drop all the discharges and so we have the admits first.  Construct the list so the admits are first, and then all the rest of the assertions.
- field **asserted_at** is when the assertion was reported, not necessarily when the event happened.


## Miscellaneous rails console calls

- Populations with mds assessments
```
MDSAssessment.where.not(member_id: nil).includes(:member).map{|m| m.member.population_id}
```
- Patients with mds assessments
```
MDSAssessment.where.not(member_id: nil).includes(:member).map{|m| m.member.patient_identity.last if m.member.population_id == "menorah-center-for-rehabilitation-and-nursing-care"}.compact.sort.reverse
```

- HRCP's with mds assessments
```
HospitalReferredCarePeriod.where(population_id: "menorah-center-for-rehabilitation-and-nursing-care").includes(:member).map { |h| h.member.patient_identity.last if h.mds_assessments.count > 0 }.compact.sort
```