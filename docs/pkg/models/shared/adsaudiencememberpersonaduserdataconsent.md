# AdsAudiencememberPersonAdUserDataConsent

Whether the person agreed to their data being sent to the platform for advertising (EU DMA consent); unset = not specified

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.AdsAudiencememberPersonAdUserDataConsentGranted

// Open enum: custom values can be created with a direct type cast
custom := shared.AdsAudiencememberPersonAdUserDataConsent("custom_value")
```


## Values

| Name                                              | Value                                             |
| ------------------------------------------------- | ------------------------------------------------- |
| `AdsAudiencememberPersonAdUserDataConsentGranted` | GRANTED                                           |
| `AdsAudiencememberPersonAdUserDataConsentDenied`  | DENIED                                            |