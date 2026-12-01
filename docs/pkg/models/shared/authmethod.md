# AuthMethod

How the call was authenticated

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.AuthMethodSession

// Open enum: custom values can be created with a direct type cast
custom := shared.AuthMethod("custom_value")
```


## Values

| Name                           | Value                          |
| ------------------------------ | ------------------------------ |
| `AuthMethodSession`            | session                        |
| `AuthMethodEnterpriseManaged`  | enterprise_managed             |
| `AuthMethodServiceKey`         | service_key                    |
| `AuthMethodAPIKey`             | api_key                        |
| `AuthMethodLegacyAPIKey`       | legacy_api_key                 |
| `AuthMethodMcpConnectionToken` | mcp_connection_token           |