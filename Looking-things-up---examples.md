## Looking up an HRCP corresponding to a member

```
m = Member.find(n)
p = PatientMatch.where(member: m)
HospitalReferredCarePeriod.where(patient: p)
```
