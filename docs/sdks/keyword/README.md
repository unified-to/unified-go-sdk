# Keyword

## Overview

### Available Operations

* [CreateAdsKeyword](#createadskeyword) - Create a keyword
* [GetAdsKeyword](#getadskeyword) - Retrieve a keyword
* [ListAdsKeywords](#listadskeywords) - List all keywords
* [PatchAdsKeyword](#patchadskeyword) - Update a keyword
* [RemoveAdsKeyword](#removeadskeyword) - Remove a keyword
* [UpdateAdsKeyword](#updateadskeyword) - Update a keyword

## CreateAdsKeyword

Creates a AdsKeyword. Provide the unified AdsKeyword fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsKeyword.

### Example Usage

<!-- UsageSnippet language="go" operationID="createAdsKeyword" method="post" path="/ads/{connection_id}/keyword" example="ads_keyword" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/types"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Keyword.CreateAdsKeyword(ctx, operations.CreateAdsKeywordRequest{
        AdsKeyword: shared.AdsKeyword{
            ApprovalStatus: shared.AdsKeywordApprovalStatusApprovedLimited.ToPointer(),
            BidAmount: unifiedgosdk.Pointer[float64](1.4326869390904902),
            CreatedAt: types.MustNewTimeFromString("2019-02-09T06:31:13.682Z"),
            FinalURL: unifiedgosdk.Pointer("https://focused-utilization.info/"),
            ID: unifiedgosdk.Pointer("28e8a0a4-417e-4f7f-945a-0475bfa7013b"),
            IsNegative: unifiedgosdk.Pointer(false),
            MatchType: shared.AdsKeywordMatchTypePhrase.ToPointer(),
            Metadata: []shared.AdsMetadata{},
            QualityScore: unifiedgosdk.Pointer[float64](10.0),
            Status: shared.AdsKeywordStatusPaused.ToPointer(),
            Text: "trail running shoes",
            UpdatedAt: types.MustNewTimeFromString("2020-12-18T12:37:10.698Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsKeyword != nil {
        switch res.AdsKeyword.Mapped.Type {
            case shared.AdsKeywordMappedTypeMapOfAny:
                // res.AdsKeyword.Mapped.MapOfAny is populated
            case shared.AdsKeywordMappedTypeStr:
                // res.AdsKeyword.Mapped.Str is populated
            case shared.AdsKeywordMappedTypeNumber:
                // res.AdsKeyword.Mapped.Number is populated
            case shared.AdsKeywordMappedTypeBoolean:
                // res.AdsKeyword.Mapped.Boolean is populated
            case shared.AdsKeywordMappedTypeArrayOfAdsKeyword5:
                // res.AdsKeyword.Mapped.ArrayOfAdsKeyword5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.CreateAdsKeywordRequest](../../pkg/models/operations/createadskeywordrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.CreateAdsKeywordResponse](../../pkg/models/operations/createadskeywordresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetAdsKeyword

Retrieves a single AdsKeyword by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getAdsKeyword" method="get" path="/ads/{connection_id}/keyword/{id}" -->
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

    res, err := s.Keyword.GetAdsKeyword(ctx, operations.GetAdsKeywordRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsKeyword != nil {
        switch res.AdsKeyword.Mapped.Type {
            case shared.AdsKeywordMappedTypeMapOfAny:
                // res.AdsKeyword.Mapped.MapOfAny is populated
            case shared.AdsKeywordMappedTypeStr:
                // res.AdsKeyword.Mapped.Str is populated
            case shared.AdsKeywordMappedTypeNumber:
                // res.AdsKeyword.Mapped.Number is populated
            case shared.AdsKeywordMappedTypeBoolean:
                // res.AdsKeyword.Mapped.Boolean is populated
            case shared.AdsKeywordMappedTypeArrayOfAdsKeyword5:
                // res.AdsKeyword.Mapped.ArrayOfAdsKeyword5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `ctx`                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                  | :heavy_check_mark:                                                                     | The context to use for the request.                                                    |
| `request`                                                                              | [operations.GetAdsKeywordRequest](../../pkg/models/operations/getadskeywordrequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `opts`                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                           | :heavy_minus_sign:                                                                     | The options for this request.                                                          |

### Response

**[*operations.GetAdsKeywordResponse](../../pkg/models/operations/getadskeywordresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListAdsKeywords

Returns a list of AdsKeywords. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listAdsKeywords" method="get" path="/ads/{connection_id}/keyword" -->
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

    res, err := s.Keyword.ListAdsKeywords(ctx, operations.ListAdsKeywordsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsKeywords != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.ListAdsKeywordsRequest](../../pkg/models/operations/listadskeywordsrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.ListAdsKeywordsResponse](../../pkg/models/operations/listadskeywordsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchAdsKeyword

Updates the AdsKeyword identified by `id`. Provide the unified AdsKeyword fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchAdsKeyword" method="patch" path="/ads/{connection_id}/keyword/{id}" example="ads_keyword" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/types"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Keyword.PatchAdsKeyword(ctx, operations.PatchAdsKeywordRequest{
        AdsKeywordPatch: shared.AdsKeywordPatch{
            ApprovalStatus: shared.AdsKeywordPatchApprovalStatusApprovedLimited.ToPointer(),
            BidAmount: unifiedgosdk.Pointer[float64](1.4326869390904902),
            CreatedAt: types.MustNewTimeFromString("2019-02-09T06:31:13.682Z"),
            FinalURL: unifiedgosdk.Pointer("https://focused-utilization.info/"),
            ID: unifiedgosdk.Pointer("05827ac0-ada2-4de0-b8ef-629a8b4884c5"),
            IsNegative: unifiedgosdk.Pointer(false),
            MatchType: shared.AdsKeywordPatchMatchTypePhrase.ToPointer(),
            Metadata: []shared.AdsMetadata{},
            QualityScore: unifiedgosdk.Pointer[float64](10.0),
            Status: shared.AdsKeywordPatchStatusPaused.ToPointer(),
            Text: unifiedgosdk.Pointer("trail running shoes"),
            UpdatedAt: types.MustNewTimeFromString("2020-12-18T12:37:10.700Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsKeyword != nil {
        switch res.AdsKeyword.Mapped.Type {
            case shared.AdsKeywordMappedTypeMapOfAny:
                // res.AdsKeyword.Mapped.MapOfAny is populated
            case shared.AdsKeywordMappedTypeStr:
                // res.AdsKeyword.Mapped.Str is populated
            case shared.AdsKeywordMappedTypeNumber:
                // res.AdsKeyword.Mapped.Number is populated
            case shared.AdsKeywordMappedTypeBoolean:
                // res.AdsKeyword.Mapped.Boolean is populated
            case shared.AdsKeywordMappedTypeArrayOfAdsKeyword5:
                // res.AdsKeyword.Mapped.ArrayOfAdsKeyword5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.PatchAdsKeywordRequest](../../pkg/models/operations/patchadskeywordrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.PatchAdsKeywordResponse](../../pkg/models/operations/patchadskeywordresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveAdsKeyword

Deletes the AdsKeyword identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeAdsKeyword" method="delete" path="/ads/{connection_id}/keyword/{id}" -->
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

    res, err := s.Keyword.RemoveAdsKeyword(ctx, operations.RemoveAdsKeywordRequest{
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
| `request`                                                                                    | [operations.RemoveAdsKeywordRequest](../../pkg/models/operations/removeadskeywordrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.RemoveAdsKeywordResponse](../../pkg/models/operations/removeadskeywordresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateAdsKeyword

Updates the AdsKeyword identified by `id`. Provide the unified AdsKeyword fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateAdsKeyword" method="put" path="/ads/{connection_id}/keyword/{id}" example="ads_keyword" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/types"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Keyword.UpdateAdsKeyword(ctx, operations.UpdateAdsKeywordRequest{
        AdsKeyword: shared.AdsKeyword{
            ApprovalStatus: shared.AdsKeywordApprovalStatusApprovedLimited.ToPointer(),
            BidAmount: unifiedgosdk.Pointer[float64](1.4326869390904902),
            CreatedAt: types.MustNewTimeFromString("2019-02-09T06:31:13.682Z"),
            FinalURL: unifiedgosdk.Pointer("https://focused-utilization.info/"),
            ID: unifiedgosdk.Pointer("8aa93d65-8f5e-409b-b404-fb27dd81d488"),
            IsNegative: unifiedgosdk.Pointer(false),
            MatchType: shared.AdsKeywordMatchTypePhrase.ToPointer(),
            Metadata: []shared.AdsMetadata{},
            QualityScore: unifiedgosdk.Pointer[float64](10.0),
            Status: shared.AdsKeywordStatusPaused.ToPointer(),
            Text: "trail running shoes",
            UpdatedAt: types.MustNewTimeFromString("2020-12-18T12:37:10.699Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsKeyword != nil {
        switch res.AdsKeyword.Mapped.Type {
            case shared.AdsKeywordMappedTypeMapOfAny:
                // res.AdsKeyword.Mapped.MapOfAny is populated
            case shared.AdsKeywordMappedTypeStr:
                // res.AdsKeyword.Mapped.Str is populated
            case shared.AdsKeywordMappedTypeNumber:
                // res.AdsKeyword.Mapped.Number is populated
            case shared.AdsKeywordMappedTypeBoolean:
                // res.AdsKeyword.Mapped.Boolean is populated
            case shared.AdsKeywordMappedTypeArrayOfAdsKeyword5:
                // res.AdsKeyword.Mapped.ArrayOfAdsKeyword5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.UpdateAdsKeywordRequest](../../pkg/models/operations/updateadskeywordrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.UpdateAdsKeywordResponse](../../pkg/models/operations/updateadskeywordresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |