# HrisVisaStatus

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.HrisVisaStatusActive

// Open enum: custom values can be created with a direct type cast
custom := shared.HrisVisaStatus("custom_value")
```


## Values

| Name                    | Value                   |
| ----------------------- | ----------------------- |
| `HrisVisaStatusActive`  | ACTIVE                  |
| `HrisVisaStatusExpired` | EXPIRED                 |
| `HrisVisaStatusPending` | PENDING                 |
| `HrisVisaStatusRevoked` | REVOKED                 |