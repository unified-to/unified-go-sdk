# HealthcarePatientRecordIssueObjectType

The object type the issue is about

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.HealthcarePatientRecordIssueObjectTypeEncounter

// Open enum: custom values can be created with a direct type cast
custom := shared.HealthcarePatientRecordIssueObjectType("custom_value")
```


## Values

| Name                                                 | Value                                                |
| ---------------------------------------------------- | ---------------------------------------------------- |
| `HealthcarePatientRecordIssueObjectTypeEncounter`    | ENCOUNTER                                            |
| `HealthcarePatientRecordIssueObjectTypeCondition`    | CONDITION                                            |
| `HealthcarePatientRecordIssueObjectTypeAllergy`      | ALLERGY                                              |
| `HealthcarePatientRecordIssueObjectTypeMedication`   | MEDICATION                                           |
| `HealthcarePatientRecordIssueObjectTypeObservation`  | OBSERVATION                                          |
| `HealthcarePatientRecordIssueObjectTypeImmunization` | IMMUNIZATION                                         |
| `HealthcarePatientRecordIssueObjectTypeDocument`     | DOCUMENT                                             |
| `HealthcarePatientRecordIssueObjectTypeProcedure`    | PROCEDURE                                            |
| `HealthcarePatientRecordIssueObjectTypeReport`       | REPORT                                               |
| `HealthcarePatientRecordIssueObjectTypeCareplan`     | CAREPLAN                                             |
| `HealthcarePatientRecordIssueObjectTypeGoal`         | GOAL                                                 |
| `HealthcarePatientRecordIssueObjectTypeCoverage`     | COVERAGE                                             |
| `HealthcarePatientRecordIssueObjectTypeAppointment`  | APPOINTMENT                                          |