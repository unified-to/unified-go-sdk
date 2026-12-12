# AdsConversioneventAdPersonalizationConsent

Whether the person agreed to personalized advertising (EU DMA consent); unset = not specified

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.AdsConversioneventAdPersonalizationConsentGranted

// Open enum: custom values can be created with a direct type cast
custom := shared.AdsConversioneventAdPersonalizationConsent("custom_value")
```


## Values

| Name                                                | Value                                               |
| --------------------------------------------------- | --------------------------------------------------- |
| `AdsConversioneventAdPersonalizationConsentGranted` | GRANTED                                             |
| `AdsConversioneventAdPersonalizationConsentDenied`  | DENIED                                              |