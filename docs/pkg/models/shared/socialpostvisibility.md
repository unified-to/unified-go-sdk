# SocialPostVisibility

Who can see the post

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.SocialPostVisibilityPublic

// Open enum: custom values can be created with a direct type cast
custom := shared.SocialPostVisibility("custom_value")
```


## Values

| Name                            | Value                           |
| ------------------------------- | ------------------------------- |
| `SocialPostVisibilityPublic`    | PUBLIC                          |
| `SocialPostVisibilityUnlisted`  | UNLISTED                        |
| `SocialPostVisibilityPrivate`   | PRIVATE                         |
| `SocialPostVisibilityFollowers` | FOLLOWERS                       |
| `SocialPostVisibilityOther`     | OTHER                           |