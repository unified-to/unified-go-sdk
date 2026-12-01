# PropertyChargeType

the normalized charge type

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.PropertyChargeTypeRent

// Open enum: custom values can be created with a direct type cast
custom := shared.PropertyChargeType("custom_value")
```


## Values

| Name                        | Value                       |
| --------------------------- | --------------------------- |
| `PropertyChargeTypeRent`    | RENT                        |
| `PropertyChargeTypeDeposit` | DEPOSIT                     |
| `PropertyChargeTypeFee`     | FEE                         |
| `PropertyChargeTypeLateFee` | LATE_FEE                    |
| `PropertyChargeTypeUtility` | UTILITY                     |
| `PropertyChargeTypeCredit`  | CREDIT                      |
| `PropertyChargeTypeOther`   | OTHER                       |