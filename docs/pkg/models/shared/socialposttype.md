# SocialPostType

The kind of post

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.SocialPostTypePost

// Open enum: custom values can be created with a direct type cast
custom := shared.SocialPostType("custom_value")
```


## Values

| Name                     | Value                    |
| ------------------------ | ------------------------ |
| `SocialPostTypePost`     | POST                     |
| `SocialPostTypeReply`    | REPLY                    |
| `SocialPostTypeRepost`   | REPOST                   |
| `SocialPostTypeQuote`    | QUOTE                    |
| `SocialPostTypeEvent`    | EVENT                    |
| `SocialPostTypeOffer`    | OFFER                    |
| `SocialPostTypeAlert`    | ALERT                    |
| `SocialPostTypeStory`    | STORY                    |
| `SocialPostTypeReel`     | REEL                     |
| `SocialPostTypeShort`    | SHORT                    |
| `SocialPostTypeCarousel` | CAROUSEL                 |
| `SocialPostTypeOther`    | OTHER                    |