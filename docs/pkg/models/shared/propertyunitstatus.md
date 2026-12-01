# PropertyUnitStatus

the occupancy status of the unit

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.PropertyUnitStatusVacant

// Open enum: custom values can be created with a direct type cast
custom := shared.PropertyUnitStatus("custom_value")
```


## Values

| Name                            | Value                           |
| ------------------------------- | ------------------------------- |
| `PropertyUnitStatusVacant`      | VACANT                          |
| `PropertyUnitStatusOccupied`    | OCCUPIED                        |
| `PropertyUnitStatusNotice`      | NOTICE                          |
| `PropertyUnitStatusUnavailable` | UNAVAILABLE                     |
| `PropertyUnitStatusOther`       | OTHER                           |