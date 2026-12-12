# AdsConversionStatus

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.AdsConversionStatusUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.AdsConversionStatus("custom_value")
```


## Values

| Name                                      | Value                                     |
| ----------------------------------------- | ----------------------------------------- |
| `AdsConversionStatusUnspecified`          | UNSPECIFIED                               |
| `AdsConversionStatusActive`               | ACTIVE                                    |
| `AdsConversionStatusPaused`               | PAUSED                                    |
| `AdsConversionStatusArchived`             | ARCHIVED                                  |
| `AdsConversionStatusDraft`                | DRAFT                                     |
| `AdsConversionStatusScheduledForDeletion` | SCHEDULED_FOR_DELETION                    |
| `AdsConversionStatusProcessing`           | PROCESSING                                |
| `AdsConversionStatusProcessingFailed`     | PROCESSING_FAILED                         |