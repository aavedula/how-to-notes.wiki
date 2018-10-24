[[Back|Connect - technical notes]]

## Background

[[ Trello link | https://trello.com/c/V9mAI20Z ]]

A patient is considered to be *at risk* if he/she meets certain criteria.  The first criterion to be implemented is whether or not the patient has been to an emergency department more than four times in the past year. 

The patient's timeline page will contain a section to the right of the other patient that should indicate whether or not a patient is at risk.  

If the patient is at risk, there should be:
* a red alert icon
* a header in red text
* a message describing the type of risk
* a box with a red background and border containing the icon and header, and message.

If the patient is not at risk, there should be:
* an alert icon and header in the standard font colour
* a message in italics and the standard font colour

and there should be no box.

The feature involves both front end and back end changes.  The following describe the major components of the feature.

# Backend
* PatientRisks
A model that contains methods to calculate a patient's risk indicators.  
* PatientRisksPresenter
A model that converts that PatientRisks data to a JSON format suitable to pass to the front end.

# Frontend
