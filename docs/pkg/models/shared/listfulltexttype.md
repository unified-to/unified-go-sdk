# ListFulltextType

How deep query and fulltext search with parent_id: children = direct children only (expand is ignored), subtree = every level below, both = direct children unless expand=true

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.ListFulltextTypeChildren

// Open enum: custom values can be created with a direct type cast
custom := shared.ListFulltextType("custom_value")
```


## Values

| Name                       | Value                      |
| -------------------------- | -------------------------- |
| `ListFulltextTypeChildren` | children                   |
| `ListFulltextTypeSubtree`  | subtree                    |
| `ListFulltextTypeBoth`     | both                       |