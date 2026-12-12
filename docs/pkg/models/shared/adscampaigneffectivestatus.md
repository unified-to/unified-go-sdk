# AdsCampaignEffectiveStatus

read-only; controlled by the provider (whether/why the campaign can serve), unlike the user-managed status

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.AdsCampaignEffectiveStatusUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.AdsCampaignEffectiveStatus("custom_value")
```


## Values

| Name                                      | Value                                     |
| ----------------------------------------- | ----------------------------------------- |
| `AdsCampaignEffectiveStatusUnspecified`   | UNSPECIFIED                               |
| `AdsCampaignEffectiveStatusServing`       | SERVING                                   |
| `AdsCampaignEffectiveStatusLimited`       | LIMITED                                   |
| `AdsCampaignEffectiveStatusLearning`      | LEARNING                                  |
| `AdsCampaignEffectiveStatusPaused`        | PAUSED                                    |
| `AdsCampaignEffectiveStatusPending`       | PENDING                                   |
| `AdsCampaignEffectiveStatusEnded`         | ENDED                                     |
| `AdsCampaignEffectiveStatusMisconfigured` | MISCONFIGURED                             |
| `AdsCampaignEffectiveStatusNotEligible`   | NOT_ELIGIBLE                              |
| `AdsCampaignEffectiveStatusArchived`      | ARCHIVED                                  |
| `AdsCampaignEffectiveStatusRemoved`       | REMOVED                                   |