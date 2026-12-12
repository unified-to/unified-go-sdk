# AdsConversioneventType

CONVERSION uploads a new conversion; RETRACTION / RESTATEMENT adjust an earlier one

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.AdsConversioneventTypeConversion

// Open enum: custom values can be created with a direct type cast
custom := shared.AdsConversioneventType("custom_value")
```


## Values

| Name                                | Value                               |
| ----------------------------------- | ----------------------------------- |
| `AdsConversioneventTypeConversion`  | CONVERSION                          |
| `AdsConversioneventTypeRetraction`  | RETRACTION                          |
| `AdsConversioneventTypeRestatement` | RESTATEMENT                         |