# PlmPartSource

Whether a part is made in-house or bought

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.PlmPartSourceMake

// Open enum: custom values can be created with a direct type cast
custom := shared.PlmPartSource("custom_value")
```


## Values

| Name                 | Value                |
| -------------------- | -------------------- |
| `PlmPartSourceMake`  | MAKE                 |
| `PlmPartSourceBuy`   | BUY                  |
| `PlmPartSourceOther` | OTHER                |