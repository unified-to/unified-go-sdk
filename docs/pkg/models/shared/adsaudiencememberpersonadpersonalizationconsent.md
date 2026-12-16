# AdsAudiencememberPersonAdPersonalizationConsent

Whether the person agreed to personalized advertising (EU DMA consent); unset = not specified

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.AdsAudiencememberPersonAdPersonalizationConsentGranted

// Open enum: custom values can be created with a direct type cast
custom := shared.AdsAudiencememberPersonAdPersonalizationConsent("custom_value")
```


## Values

| Name                                                     | Value                                                    |
| -------------------------------------------------------- | -------------------------------------------------------- |
| `AdsAudiencememberPersonAdPersonalizationConsentGranted` | GRANTED                                                  |
| `AdsAudiencememberPersonAdPersonalizationConsentDenied`  | DENIED                                                   |