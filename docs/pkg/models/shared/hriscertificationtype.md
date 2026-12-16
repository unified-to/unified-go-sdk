# HrisCertificationType

whether this is a certification or a professional license

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.HrisCertificationTypeCertification

// Open enum: custom values can be created with a direct type cast
custom := shared.HrisCertificationType("custom_value")
```


## Values

| Name                                 | Value                                |
| ------------------------------------ | ------------------------------------ |
| `HrisCertificationTypeCertification` | CERTIFICATION                        |
| `HrisCertificationTypeLicense`       | LICENSE                              |
| `HrisCertificationTypeOther`         | OTHER                                |