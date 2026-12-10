# HrisVisaType

whether this is a visa, a work permit or a residence permit

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.HrisVisaTypeVisa

// Open enum: custom values can be created with a direct type cast
custom := shared.HrisVisaType("custom_value")
```


## Values

| Name                          | Value                         |
| ----------------------------- | ----------------------------- |
| `HrisVisaTypeVisa`            | VISA                          |
| `HrisVisaTypeWorkPermit`      | WORK_PERMIT                   |
| `HrisVisaTypeResidencePermit` | RESIDENCE_PERMIT              |