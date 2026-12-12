# CountType

ONE: one conversion per click; EVERY: every conversion after a click

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.CountTypeOne

// Open enum: custom values can be created with a direct type cast
custom := shared.CountType("custom_value")
```


## Values

| Name             | Value            |
| ---------------- | ---------------- |
| `CountTypeOne`   | ONE              |
| `CountTypeEvery` | EVERY            |