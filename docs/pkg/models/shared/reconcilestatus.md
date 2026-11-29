# ReconcileStatus

Bank reconciliation state of the transaction

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.ReconcileStatusUnreconciled

// Open enum: custom values can be created with a direct type cast
custom := shared.ReconcileStatus("custom_value")
```


## Values

| Name                          | Value                         |
| ----------------------------- | ----------------------------- |
| `ReconcileStatusUnreconciled` | UNRECONCILED                  |
| `ReconcileStatusCleared`      | CLEARED                       |
| `ReconcileStatusReconciled`   | RECONCILED                    |