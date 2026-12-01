# PropertyResidentStatus

the resident status

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.PropertyResidentStatusApplicant

// Open enum: custom values can be created with a direct type cast
custom := shared.PropertyResidentStatus("custom_value")
```


## Values

| Name                              | Value                             |
| --------------------------------- | --------------------------------- |
| `PropertyResidentStatusApplicant` | APPLICANT                         |
| `PropertyResidentStatusFuture`    | FUTURE                            |
| `PropertyResidentStatusCurrent`   | CURRENT                           |
| `PropertyResidentStatusNotice`    | NOTICE                            |
| `PropertyResidentStatusPast`      | PAST                              |
| `PropertyResidentStatusOther`     | OTHER                             |