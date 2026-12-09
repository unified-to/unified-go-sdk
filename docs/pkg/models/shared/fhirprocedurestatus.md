# FhirProcedureStatus

preparation | in-progress | not-done | on-hold | stopped | completed | entered-in-error | unknown

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.FhirProcedureStatusPreparation

// Open enum: custom values can be created with a direct type cast
custom := shared.FhirProcedureStatus("custom_value")
```


## Values

| Name                                | Value                               |
| ----------------------------------- | ----------------------------------- |
| `FhirProcedureStatusPreparation`    | preparation                         |
| `FhirProcedureStatusInProgress`     | in-progress                         |
| `FhirProcedureStatusNotDone`        | not-done                            |
| `FhirProcedureStatusOnHold`         | on-hold                             |
| `FhirProcedureStatusStopped`        | stopped                             |
| `FhirProcedureStatusCompleted`      | completed                           |
| `FhirProcedureStatusEnteredInError` | entered-in-error                    |
| `FhirProcedureStatusUnknown`        | unknown                             |