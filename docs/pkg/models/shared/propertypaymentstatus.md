# PropertyPaymentStatus

the payment status

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.PropertyPaymentStatusPending

// Open enum: custom values can be created with a direct type cast
custom := shared.PropertyPaymentStatus("custom_value")
```


## Values

| Name                             | Value                            |
| -------------------------------- | -------------------------------- |
| `PropertyPaymentStatusPending`   | PENDING                          |
| `PropertyPaymentStatusCompleted` | COMPLETED                        |
| `PropertyPaymentStatusFailed`    | FAILED                           |
| `PropertyPaymentStatusReversed`  | REVERSED                         |
| `PropertyPaymentStatusOther`     | OTHER                            |