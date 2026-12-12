# ApprovalStatus

read-only; provider policy review outcome

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.ApprovalStatusApproved

// Open enum: custom values can be created with a direct type cast
custom := shared.ApprovalStatus("custom_value")
```


## Values

| Name                            | Value                           |
| ------------------------------- | ------------------------------- |
| `ApprovalStatusApproved`        | APPROVED                        |
| `ApprovalStatusApprovedLimited` | APPROVED_LIMITED                |
| `ApprovalStatusDisapproved`     | DISAPPROVED                     |
| `ApprovalStatusUnderReview`     | UNDER_REVIEW                    |