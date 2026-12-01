# PropertyLeaseStatus

the lease status

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.PropertyLeaseStatusPending

// Open enum: custom values can be created with a direct type cast
custom := shared.PropertyLeaseStatus("custom_value")
```


## Values

| Name                            | Value                           |
| ------------------------------- | ------------------------------- |
| `PropertyLeaseStatusPending`    | PENDING                         |
| `PropertyLeaseStatusFuture`     | FUTURE                          |
| `PropertyLeaseStatusActive`     | ACTIVE                          |
| `PropertyLeaseStatusNotice`     | NOTICE                          |
| `PropertyLeaseStatusExpired`    | EXPIRED                         |
| `PropertyLeaseStatusTerminated` | TERMINATED                      |
| `PropertyLeaseStatusCancelled`  | CANCELLED                       |
| `PropertyLeaseStatusOther`      | OTHER                           |