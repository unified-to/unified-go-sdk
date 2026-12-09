# FhirDocumentReferenceStatus

current | superseded | entered-in-error

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.FhirDocumentReferenceStatusCurrent

// Open enum: custom values can be created with a direct type cast
custom := shared.FhirDocumentReferenceStatus("custom_value")
```


## Values

| Name                                        | Value                                       |
| ------------------------------------------- | ------------------------------------------- |
| `FhirDocumentReferenceStatusCurrent`        | current                                     |
| `FhirDocumentReferenceStatusSuperseded`     | superseded                                  |
| `FhirDocumentReferenceStatusEnteredInError` | entered-in-error                            |