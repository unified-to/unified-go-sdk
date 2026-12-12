# PropertyAdsReportMetricsAdEffectiveStatus

read-only; whether / why the ad can serve, like the campaign and group effective_status

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.PropertyAdsReportMetricsAdEffectiveStatusUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.PropertyAdsReportMetricsAdEffectiveStatus("custom_value")
```


## Values

| Name                                                     | Value                                                    |
| -------------------------------------------------------- | -------------------------------------------------------- |
| `PropertyAdsReportMetricsAdEffectiveStatusUnspecified`   | UNSPECIFIED                                              |
| `PropertyAdsReportMetricsAdEffectiveStatusServing`       | SERVING                                                  |
| `PropertyAdsReportMetricsAdEffectiveStatusLimited`       | LIMITED                                                  |
| `PropertyAdsReportMetricsAdEffectiveStatusLearning`      | LEARNING                                                 |
| `PropertyAdsReportMetricsAdEffectiveStatusPaused`        | PAUSED                                                   |
| `PropertyAdsReportMetricsAdEffectiveStatusPending`       | PENDING                                                  |
| `PropertyAdsReportMetricsAdEffectiveStatusEnded`         | ENDED                                                    |
| `PropertyAdsReportMetricsAdEffectiveStatusMisconfigured` | MISCONFIGURED                                            |
| `PropertyAdsReportMetricsAdEffectiveStatusNotEligible`   | NOT_ELIGIBLE                                             |
| `PropertyAdsReportMetricsAdEffectiveStatusArchived`      | ARCHIVED                                                 |
| `PropertyAdsReportMetricsAdEffectiveStatusRemoved`       | REMOVED                                                  |