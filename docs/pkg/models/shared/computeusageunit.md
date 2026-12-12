# ComputeUsageUnit

Unit of quantity

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.ComputeUsageUnitGpuHour

// Open enum: custom values can be created with a direct type cast
custom := shared.ComputeUsageUnit("custom_value")
```


## Values

| Name                         | Value                        |
| ---------------------------- | ---------------------------- |
| `ComputeUsageUnitGpuHour`    | GPU_HOUR                     |
| `ComputeUsageUnitVcpuSecond` | VCPU_SECOND                  |
| `ComputeUsageUnitGbSecond`   | GB_SECOND                    |
| `ComputeUsageUnitGbMonth`    | GB_MONTH                     |
| `ComputeUsageUnitByte`       | BYTE                         |
| `ComputeUsageUnitSecond`     | SECOND                       |
| `ComputeUsageUnitOther`      | OTHER                        |