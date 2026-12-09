# DocStatus

preliminary | final (preliminary: an unsigned draft awaiting sign-off)

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.DocStatusPreliminary

// Open enum: custom values can be created with a direct type cast
custom := shared.DocStatus("custom_value")
```


## Values

| Name                      | Value                     |
| ------------------------- | ------------------------- |
| `DocStatusPreliminary`    | preliminary               |
| `DocStatusFinal`          | final                     |
| `DocStatusAmended`        | amended                   |
| `DocStatusEnteredInError` | entered-in-error          |