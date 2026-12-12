# Source

Where the conversion happened (Meta action_source)

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.SourceWebsite

// Open enum: custom values can be created with a direct type cast
custom := shared.Source("custom_value")
```


## Values

| Name                      | Value                     |
| ------------------------- | ------------------------- |
| `SourceWebsite`           | WEBSITE                   |
| `SourceApp`               | APP                       |
| `SourceEmail`             | EMAIL                     |
| `SourcePhoneCall`         | PHONE_CALL                |
| `SourceChat`              | CHAT                      |
| `SourcePhysicalStore`     | PHYSICAL_STORE            |
| `SourceBusinessMessaging` | BUSINESS_MESSAGING        |
| `SourceSystemGenerated`   | SYSTEM_GENERATED          |
| `SourceOther`             | OTHER                     |