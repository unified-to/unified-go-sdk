# DestinationType

Where people go when they act on the ad

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.DestinationTypeWebsite

// Open enum: custom values can be created with a direct type cast
custom := shared.DestinationType("custom_value")
```


## Values

| Name                             | Value                            |
| -------------------------------- | -------------------------------- |
| `DestinationTypeWebsite`         | WEBSITE                          |
| `DestinationTypeApp`             | APP                              |
| `DestinationTypeMessaging`       | MESSAGING                        |
| `DestinationTypeMessenger`       | MESSENGER                        |
| `DestinationTypeWhatsapp`        | WHATSAPP                         |
| `DestinationTypeInstagramDirect` | INSTAGRAM_DIRECT                 |
| `DestinationTypeLeadForm`        | LEAD_FORM                        |
| `DestinationTypePhoneCall`       | PHONE_CALL                       |
| `DestinationTypeProfile`         | PROFILE                          |
| `DestinationTypeShop`            | SHOP                             |
| `DestinationTypeOnAd`            | ON_AD                            |
| `DestinationTypeOther`           | OTHER                            |