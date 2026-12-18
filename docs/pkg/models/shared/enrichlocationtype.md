# EnrichLocationType

How precisely the result matches: a rooftop or interpolated address, an intersection, a street, or a postal code, city, region, country or place

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.EnrichLocationTypeRooftop

// Open enum: custom values can be created with a direct type cast
custom := shared.EnrichLocationType("custom_value")
```


## Values

| Name                             | Value                            |
| -------------------------------- | -------------------------------- |
| `EnrichLocationTypeRooftop`      | ROOFTOP                          |
| `EnrichLocationTypeInterpolated` | INTERPOLATED                     |
| `EnrichLocationTypeIntersection` | INTERSECTION                     |
| `EnrichLocationTypeStreet`       | STREET                           |
| `EnrichLocationTypePostalCode`   | POSTAL_CODE                      |
| `EnrichLocationTypeCity`         | CITY                             |
| `EnrichLocationTypeRegion`       | REGION                           |
| `EnrichLocationTypeCountry`      | COUNTRY                          |
| `EnrichLocationTypePlace`        | PLACE                            |
| `EnrichLocationTypeOther`        | OTHER                            |