# Post

## Overview

### Available Operations

* [CreateSocialPost](#createsocialpost) - Create a post
* [GetSocialPost](#getsocialpost) - Retrieve a post
* [ListSocialPosts](#listsocialposts) - List all posts
* [PatchSocialPost](#patchsocialpost) - Update a post
* [RemoveSocialPost](#removesocialpost) - Remove a post
* [UpdateSocialPost](#updatesocialpost) - Update a post

## CreateSocialPost

Creates a SocialPost. Provide the unified SocialPost fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created SocialPost.

### Example Usage

<!-- UsageSnippet language="go" operationID="createSocialPost" method="post" path="/social/{connection_id}/post" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Post.CreateSocialPost(ctx, operations.CreateSocialPostRequest{
        SocialPost: shared.SocialPost{},
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.SocialPost != nil {
        switch res.SocialPost.Mapped.Type {
            case shared.SocialPostMappedTypeMapOfAny:
                // res.SocialPost.Mapped.MapOfAny is populated
            case shared.SocialPostMappedTypeStr:
                // res.SocialPost.Mapped.Str is populated
            case shared.SocialPostMappedTypeNumber:
                // res.SocialPost.Mapped.Number is populated
            case shared.SocialPostMappedTypeBoolean:
                // res.SocialPost.Mapped.Boolean is populated
            case shared.SocialPostMappedTypeArrayOfSocialPost5:
                // res.SocialPost.Mapped.ArrayOfSocialPost5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.CreateSocialPostRequest](../../pkg/models/operations/createsocialpostrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.CreateSocialPostResponse](../../pkg/models/operations/createsocialpostresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetSocialPost

Retrieves a single SocialPost by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getSocialPost" method="get" path="/social/{connection_id}/post/{id}" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Post.GetSocialPost(ctx, operations.GetSocialPostRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.SocialPost != nil {
        switch res.SocialPost.Mapped.Type {
            case shared.SocialPostMappedTypeMapOfAny:
                // res.SocialPost.Mapped.MapOfAny is populated
            case shared.SocialPostMappedTypeStr:
                // res.SocialPost.Mapped.Str is populated
            case shared.SocialPostMappedTypeNumber:
                // res.SocialPost.Mapped.Number is populated
            case shared.SocialPostMappedTypeBoolean:
                // res.SocialPost.Mapped.Boolean is populated
            case shared.SocialPostMappedTypeArrayOfSocialPost5:
                // res.SocialPost.Mapped.ArrayOfSocialPost5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `ctx`                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                  | :heavy_check_mark:                                                                     | The context to use for the request.                                                    |
| `request`                                                                              | [operations.GetSocialPostRequest](../../pkg/models/operations/getsocialpostrequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `opts`                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                           | :heavy_minus_sign:                                                                     | The options for this request.                                                          |

### Response

**[*operations.GetSocialPostResponse](../../pkg/models/operations/getsocialpostresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListSocialPosts

Returns a list of SocialPosts. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listSocialPosts" method="get" path="/social/{connection_id}/post" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Post.ListSocialPosts(ctx, operations.ListSocialPostsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.SocialPosts != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.ListSocialPostsRequest](../../pkg/models/operations/listsocialpostsrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.ListSocialPostsResponse](../../pkg/models/operations/listsocialpostsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchSocialPost

Updates the SocialPost identified by `id`. Provide the unified SocialPost fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchSocialPost" method="patch" path="/social/{connection_id}/post/{id}" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Post.PatchSocialPost(ctx, operations.PatchSocialPostRequest{
        SocialPost: shared.SocialPost{},
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.SocialPost != nil {
        switch res.SocialPost.Mapped.Type {
            case shared.SocialPostMappedTypeMapOfAny:
                // res.SocialPost.Mapped.MapOfAny is populated
            case shared.SocialPostMappedTypeStr:
                // res.SocialPost.Mapped.Str is populated
            case shared.SocialPostMappedTypeNumber:
                // res.SocialPost.Mapped.Number is populated
            case shared.SocialPostMappedTypeBoolean:
                // res.SocialPost.Mapped.Boolean is populated
            case shared.SocialPostMappedTypeArrayOfSocialPost5:
                // res.SocialPost.Mapped.ArrayOfSocialPost5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.PatchSocialPostRequest](../../pkg/models/operations/patchsocialpostrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.PatchSocialPostResponse](../../pkg/models/operations/patchsocialpostresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveSocialPost

Deletes the SocialPost identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeSocialPost" method="delete" path="/social/{connection_id}/post/{id}" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Post.RemoveSocialPost(ctx, operations.RemoveSocialPostRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.RemoveSocialPostRequest](../../pkg/models/operations/removesocialpostrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.RemoveSocialPostResponse](../../pkg/models/operations/removesocialpostresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateSocialPost

Updates the SocialPost identified by `id`. Provide the unified SocialPost fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateSocialPost" method="put" path="/social/{connection_id}/post/{id}" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Post.UpdateSocialPost(ctx, operations.UpdateSocialPostRequest{
        SocialPost: shared.SocialPost{},
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.SocialPost != nil {
        switch res.SocialPost.Mapped.Type {
            case shared.SocialPostMappedTypeMapOfAny:
                // res.SocialPost.Mapped.MapOfAny is populated
            case shared.SocialPostMappedTypeStr:
                // res.SocialPost.Mapped.Str is populated
            case shared.SocialPostMappedTypeNumber:
                // res.SocialPost.Mapped.Number is populated
            case shared.SocialPostMappedTypeBoolean:
                // res.SocialPost.Mapped.Boolean is populated
            case shared.SocialPostMappedTypeArrayOfSocialPost5:
                // res.SocialPost.Mapped.ArrayOfSocialPost5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.UpdateSocialPostRequest](../../pkg/models/operations/updatesocialpostrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.UpdateSocialPostResponse](../../pkg/models/operations/updatesocialpostresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |