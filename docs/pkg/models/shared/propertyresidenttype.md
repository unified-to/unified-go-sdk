# PropertyResidentType

the role of the resident on the lease

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.PropertyResidentTypePrimary

// Open enum: custom values can be created with a direct type cast
custom := shared.PropertyResidentType("custom_value")
```


## Values

| Name                             | Value                            |
| -------------------------------- | -------------------------------- |
| `PropertyResidentTypePrimary`    | PRIMARY                          |
| `PropertyResidentTypeCoResident` | CO_RESIDENT                      |
| `PropertyResidentTypeOccupant`   | OCCUPANT                         |
| `PropertyResidentTypeGuarantor`  | GUARANTOR                        |
| `PropertyResidentTypeOther`      | OTHER                            |