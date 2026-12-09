# FhirCoverageStatus

active | cancelled | draft | entered-in-error

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.FhirCoverageStatusActive

// Open enum: custom values can be created with a direct type cast
custom := shared.FhirCoverageStatus("custom_value")
```


## Values

| Name                               | Value                              |
| ---------------------------------- | ---------------------------------- |
| `FhirCoverageStatusActive`         | active                             |
| `FhirCoverageStatusCancelled`      | cancelled                          |
| `FhirCoverageStatusDraft`          | draft                              |
| `FhirCoverageStatusEnteredInError` | entered-in-error                   |