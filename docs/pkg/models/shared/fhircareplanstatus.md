# FhirCarePlanStatus

draft | active | on-hold | revoked | completed | entered-in-error | unknown

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.FhirCarePlanStatusDraft

// Open enum: custom values can be created with a direct type cast
custom := shared.FhirCarePlanStatus("custom_value")
```


## Values

| Name                               | Value                              |
| ---------------------------------- | ---------------------------------- |
| `FhirCarePlanStatusDraft`          | draft                              |
| `FhirCarePlanStatusActive`         | active                             |
| `FhirCarePlanStatusOnHold`         | on-hold                            |
| `FhirCarePlanStatusRevoked`        | revoked                            |
| `FhirCarePlanStatusCompleted`      | completed                          |
| `FhirCarePlanStatusEnteredInError` | entered-in-error                   |
| `FhirCarePlanStatusUnknown`        | unknown                            |