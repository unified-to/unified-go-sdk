# Method

the payment method

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.MethodAch

// Open enum: custom values can be created with a direct type cast
custom := shared.Method("custom_value")
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `MethodAch`        | ACH                |
| `MethodCreditCard` | CREDIT_CARD        |
| `MethodDebitCard`  | DEBIT_CARD         |
| `MethodCheck`      | CHECK              |
| `MethodCash`       | CASH               |
| `MethodMoneyOrder` | MONEY_ORDER        |
| `MethodOther`      | OTHER              |