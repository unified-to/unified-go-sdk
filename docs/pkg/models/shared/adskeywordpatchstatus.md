# AdsKeywordPatchStatus

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.AdsKeywordPatchStatusUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.AdsKeywordPatchStatus("custom_value")
```


## Values

| Name                                        | Value                                       |
| ------------------------------------------- | ------------------------------------------- |
| `AdsKeywordPatchStatusUnspecified`          | UNSPECIFIED                                 |
| `AdsKeywordPatchStatusActive`               | ACTIVE                                      |
| `AdsKeywordPatchStatusPaused`               | PAUSED                                      |
| `AdsKeywordPatchStatusArchived`             | ARCHIVED                                    |
| `AdsKeywordPatchStatusDraft`                | DRAFT                                       |
| `AdsKeywordPatchStatusScheduledForDeletion` | SCHEDULED_FOR_DELETION                      |
| `AdsKeywordPatchStatusProcessing`           | PROCESSING                                  |
| `AdsKeywordPatchStatusProcessingFailed`     | PROCESSING_FAILED                           |