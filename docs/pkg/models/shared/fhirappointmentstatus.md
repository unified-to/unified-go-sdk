# FhirAppointmentStatus

proposed | pending | booked | arrived | fulfilled | cancelled | noshow | entered-in-error | checked-in | waitlist

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.FhirAppointmentStatusProposed

// Open enum: custom values can be created with a direct type cast
custom := shared.FhirAppointmentStatus("custom_value")
```


## Values

| Name                                  | Value                                 |
| ------------------------------------- | ------------------------------------- |
| `FhirAppointmentStatusProposed`       | proposed                              |
| `FhirAppointmentStatusPending`        | pending                               |
| `FhirAppointmentStatusBooked`         | booked                                |
| `FhirAppointmentStatusArrived`        | arrived                               |
| `FhirAppointmentStatusFulfilled`      | fulfilled                             |
| `FhirAppointmentStatusCancelled`      | cancelled                             |
| `FhirAppointmentStatusNoshow`         | noshow                                |
| `FhirAppointmentStatusEnteredInError` | entered-in-error                      |
| `FhirAppointmentStatusCheckedIn`      | checked-in                            |
| `FhirAppointmentStatusWaitlist`       | waitlist                              |