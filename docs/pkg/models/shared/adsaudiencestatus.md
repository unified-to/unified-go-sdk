# AdsAudienceStatus

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.AdsAudienceStatusUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.AdsAudienceStatus("custom_value")
```


## Values

| Name                                    | Value                                   |
| --------------------------------------- | --------------------------------------- |
| `AdsAudienceStatusUnspecified`          | UNSPECIFIED                             |
| `AdsAudienceStatusActive`               | ACTIVE                                  |
| `AdsAudienceStatusPaused`               | PAUSED                                  |
| `AdsAudienceStatusArchived`             | ARCHIVED                                |
| `AdsAudienceStatusDraft`                | DRAFT                                   |
| `AdsAudienceStatusScheduledForDeletion` | SCHEDULED_FOR_DELETION                  |
| `AdsAudienceStatusProcessing`           | PROCESSING                              |
| `AdsAudienceStatusProcessingFailed`     | PROCESSING_FAILED                       |