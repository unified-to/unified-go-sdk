# LastFundingType

The type of the company's latest funding round

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.LastFundingTypePreSeed

// Open enum: custom values can be created with a direct type cast
custom := shared.LastFundingType("custom_value")
```


## Values

| Name                           | Value                          |
| ------------------------------ | ------------------------------ |
| `LastFundingTypePreSeed`       | PRE_SEED                       |
| `LastFundingTypeSeed`          | SEED                           |
| `LastFundingTypeSeriesA`       | SERIES_A                       |
| `LastFundingTypeSeriesB`       | SERIES_B                       |
| `LastFundingTypeSeriesC`       | SERIES_C                       |
| `LastFundingTypeSeriesD`       | SERIES_D                       |
| `LastFundingTypeSeriesEPlus`   | SERIES_E_PLUS                  |
| `LastFundingTypeDebt`          | DEBT                           |
| `LastFundingTypeGrant`         | GRANT                          |
| `LastFundingTypePrivateEquity` | PRIVATE_EQUITY                 |
| `LastFundingTypeOther`         | OTHER                          |