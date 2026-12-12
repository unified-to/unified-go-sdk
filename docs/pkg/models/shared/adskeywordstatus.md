# AdsKeywordStatus

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.AdsKeywordStatusUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.AdsKeywordStatus("custom_value")
```


## Values

| Name                                   | Value                                  |
| -------------------------------------- | -------------------------------------- |
| `AdsKeywordStatusUnspecified`          | UNSPECIFIED                            |
| `AdsKeywordStatusActive`               | ACTIVE                                 |
| `AdsKeywordStatusPaused`               | PAUSED                                 |
| `AdsKeywordStatusArchived`             | ARCHIVED                               |
| `AdsKeywordStatusDraft`                | DRAFT                                  |
| `AdsKeywordStatusScheduledForDeletion` | SCHEDULED_FOR_DELETION                 |
| `AdsKeywordStatusProcessing`           | PROCESSING                             |
| `AdsKeywordStatusProcessingFailed`     | PROCESSING_FAILED                      |