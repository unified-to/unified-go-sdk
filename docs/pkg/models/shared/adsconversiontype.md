# AdsConversionType

How conversions are recorded (website tag, app, phone call, offline upload, import)

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.AdsConversionTypeWebsite

// Open enum: custom values can be created with a direct type cast
custom := shared.AdsConversionType("custom_value")
```


## Values

| Name                             | Value                            |
| -------------------------------- | -------------------------------- |
| `AdsConversionTypeWebsite`       | WEBSITE                          |
| `AdsConversionTypeApp`           | APP                              |
| `AdsConversionTypePhoneCall`     | PHONE_CALL                       |
| `AdsConversionTypeOfflineUpload` | OFFLINE_UPLOAD                   |
| `AdsConversionTypeImport`        | IMPORT                           |
| `AdsConversionTypeOther`         | OTHER                            |