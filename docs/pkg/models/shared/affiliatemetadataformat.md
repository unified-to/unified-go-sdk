# AffiliateMetadataFormat

The data type of the custom field, which determines how `value` is formatted.

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.AffiliateMetadataFormatText

// Open enum: custom values can be created with a direct type cast
custom := shared.AffiliateMetadataFormat("custom_value")
```


## Values

| Name                                    | Value                                   |
| --------------------------------------- | --------------------------------------- |
| `AffiliateMetadataFormatText`           | TEXT                                    |
| `AffiliateMetadataFormatNumber`         | NUMBER                                  |
| `AffiliateMetadataFormatDate`           | DATE                                    |
| `AffiliateMetadataFormatBoolean`        | BOOLEAN                                 |
| `AffiliateMetadataFormatFile`           | FILE                                    |
| `AffiliateMetadataFormatTextarea`       | TEXTAREA                                |
| `AffiliateMetadataFormatSingleSelect`   | SINGLE_SELECT                           |
| `AffiliateMetadataFormatMultipleSelect` | MULTIPLE_SELECT                         |
| `AffiliateMetadataFormatMeasurement`    | MEASUREMENT                             |
| `AffiliateMetadataFormatPrice`          | PRICE                                   |
| `AffiliateMetadataFormatYesNo`          | YES_NO                                  |
| `AffiliateMetadataFormatCurrency`       | CURRENCY                                |
| `AffiliateMetadataFormatURL`            | URL                                     |