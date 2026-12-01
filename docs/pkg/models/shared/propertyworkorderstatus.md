# PropertyWorkorderStatus

the work order status

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.PropertyWorkorderStatusOpen

// Open enum: custom values can be created with a direct type cast
custom := shared.PropertyWorkorderStatus("custom_value")
```


## Values

| Name                                | Value                               |
| ----------------------------------- | ----------------------------------- |
| `PropertyWorkorderStatusOpen`       | OPEN                                |
| `PropertyWorkorderStatusInProgress` | IN_PROGRESS                         |
| `PropertyWorkorderStatusOnHold`     | ON_HOLD                             |
| `PropertyWorkorderStatusCompleted`  | COMPLETED                           |
| `PropertyWorkorderStatusCancelled`  | CANCELLED                           |
| `PropertyWorkorderStatusOther`      | OTHER                               |