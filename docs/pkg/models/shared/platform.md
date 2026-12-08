# Platform

The social network the post is published on

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.PlatformBluesky

// Open enum: custom values can be created with a direct type cast
custom := shared.Platform("custom_value")
```


## Values

| Name                     | Value                    |
| ------------------------ | ------------------------ |
| `PlatformBluesky`        | BLUESKY                  |
| `PlatformFacebook`       | FACEBOOK                 |
| `PlatformGoogleBusiness` | GOOGLE_BUSINESS          |
| `PlatformInstagram`      | INSTAGRAM                |
| `PlatformLinkedin`       | LINKEDIN                 |
| `PlatformMastodon`       | MASTODON                 |
| `PlatformPinterest`      | PINTEREST                |
| `PlatformReddit`         | REDDIT                   |
| `PlatformSnapchat`       | SNAPCHAT                 |
| `PlatformTelegram`       | TELEGRAM                 |
| `PlatformThreads`        | THREADS                  |
| `PlatformTiktok`         | TIKTOK                   |
| `PlatformTumblr`         | TUMBLR                   |
| `PlatformTwitter`        | TWITTER                  |
| `PlatformYoutube`        | YOUTUBE                  |
| `PlatformOther`          | OTHER                    |