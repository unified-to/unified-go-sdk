# LifecycleStatus

proposed | planned | accepted | active | on-hold | completed | cancelled | entered-in-error | rejected

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.LifecycleStatusProposed

// Open enum: custom values can be created with a direct type cast
custom := shared.LifecycleStatus("custom_value")
```


## Values

| Name                            | Value                           |
| ------------------------------- | ------------------------------- |
| `LifecycleStatusProposed`       | proposed                        |
| `LifecycleStatusPlanned`        | planned                         |
| `LifecycleStatusAccepted`       | accepted                        |
| `LifecycleStatusActive`         | active                          |
| `LifecycleStatusOnHold`         | on-hold                         |
| `LifecycleStatusCompleted`      | completed                       |
| `LifecycleStatusCancelled`      | cancelled                       |
| `LifecycleStatusEnteredInError` | entered-in-error                |
| `LifecycleStatusRejected`       | rejected                        |