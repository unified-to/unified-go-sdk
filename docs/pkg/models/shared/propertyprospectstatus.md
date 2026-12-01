# PropertyProspectStatus

the prospect status in the leasing pipeline

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.PropertyProspectStatusNew

// Open enum: custom values can be created with a direct type cast
custom := shared.PropertyProspectStatus("custom_value")
```


## Values

| Name                                  | Value                                 |
| ------------------------------------- | ------------------------------------- |
| `PropertyProspectStatusNew`           | NEW                                   |
| `PropertyProspectStatusContacted`     | CONTACTED                             |
| `PropertyProspectStatusTourScheduled` | TOUR_SCHEDULED                        |
| `PropertyProspectStatusToured`        | TOURED                                |
| `PropertyProspectStatusApplied`       | APPLIED                               |
| `PropertyProspectStatusApproved`      | APPROVED                              |
| `PropertyProspectStatusLeased`        | LEASED                                |
| `PropertyProspectStatusLost`          | LOST                                  |
| `PropertyProspectStatusOther`         | OTHER                                 |