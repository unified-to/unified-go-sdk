# PropertyAdsReportMetricsAdApprovalStatus

read-only; provider policy review outcome

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.PropertyAdsReportMetricsAdApprovalStatusApproved

// Open enum: custom values can be created with a direct type cast
custom := shared.PropertyAdsReportMetricsAdApprovalStatus("custom_value")
```


## Values

| Name                                                      | Value                                                     |
| --------------------------------------------------------- | --------------------------------------------------------- |
| `PropertyAdsReportMetricsAdApprovalStatusApproved`        | APPROVED                                                  |
| `PropertyAdsReportMetricsAdApprovalStatusApprovedLimited` | APPROVED_LIMITED                                          |
| `PropertyAdsReportMetricsAdApprovalStatusDisapproved`     | DISAPPROVED                                               |
| `PropertyAdsReportMetricsAdApprovalStatusUnderReview`     | UNDER_REVIEW                                              |