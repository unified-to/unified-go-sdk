# Asset

## Overview

### Available Operations

* [CreateAdsAsset](#createadsasset) - Create an asset
* [GetAdsAsset](#getadsasset) - Retrieve an asset
* [ListAdsAssets](#listadsassets) - List all assets
* [PatchAdsAsset](#patchadsasset) - Update an asset
* [UpdateAdsAsset](#updateadsasset) - Update an asset

## CreateAdsAsset

Creates a AdsAsset. Provide the unified AdsAsset fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsAsset.

### Example Usage

<!-- UsageSnippet language="go" operationID="createAdsAsset" method="post" path="/ads/{connection_id}/asset" example="ads_asset" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/types"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Asset.CreateAdsAsset(ctx, operations.CreateAdsAssetRequest{
        AdsAsset: shared.AdsAsset{
            CreatedAt: types.MustNewTimeFromString("2020-03-27T20:14:38.603Z"),
            Descriptions: []string{
                "incidunt terga nobis",
                "talus coma alienus",
            },
            FinalURL: unifiedgosdk.Pointer("https://distant-rosemary.org/"),
            ID: unifiedgosdk.Pointer("c7ef6ca8-6304-477e-9926-1ec6a020e80d"),
            IsOrganizationLevel: unifiedgosdk.Pointer(false),
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Gibson and Sons"),
            Text: unifiedgosdk.Pointer("Shop now"),
            Type: shared.AdsAssetTypeSitelink.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2020-07-11T20:11:04.842Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsAsset != nil {
        switch res.AdsAsset.Mapped.Type {
            case shared.AdsAssetMappedTypeMapOfAny:
                // res.AdsAsset.Mapped.MapOfAny is populated
            case shared.AdsAssetMappedTypeStr:
                // res.AdsAsset.Mapped.Str is populated
            case shared.AdsAssetMappedTypeNumber:
                // res.AdsAsset.Mapped.Number is populated
            case shared.AdsAssetMappedTypeBoolean:
                // res.AdsAsset.Mapped.Boolean is populated
            case shared.AdsAssetMappedTypeArrayOfAdsAsset5:
                // res.AdsAsset.Mapped.ArrayOfAdsAsset5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.CreateAdsAssetRequest](../../pkg/models/operations/createadsassetrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.CreateAdsAssetResponse](../../pkg/models/operations/createadsassetresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetAdsAsset

Retrieves a single AdsAsset by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getAdsAsset" method="get" path="/ads/{connection_id}/asset/{id}" -->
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

    res, err := s.Asset.GetAdsAsset(ctx, operations.GetAdsAssetRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsAsset != nil {
        switch res.AdsAsset.Mapped.Type {
            case shared.AdsAssetMappedTypeMapOfAny:
                // res.AdsAsset.Mapped.MapOfAny is populated
            case shared.AdsAssetMappedTypeStr:
                // res.AdsAsset.Mapped.Str is populated
            case shared.AdsAssetMappedTypeNumber:
                // res.AdsAsset.Mapped.Number is populated
            case shared.AdsAssetMappedTypeBoolean:
                // res.AdsAsset.Mapped.Boolean is populated
            case shared.AdsAssetMappedTypeArrayOfAdsAsset5:
                // res.AdsAsset.Mapped.ArrayOfAdsAsset5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `ctx`                                                                              | [context.Context](https://pkg.go.dev/context#Context)                              | :heavy_check_mark:                                                                 | The context to use for the request.                                                |
| `request`                                                                          | [operations.GetAdsAssetRequest](../../pkg/models/operations/getadsassetrequest.md) | :heavy_check_mark:                                                                 | The request object to use for the request.                                         |
| `opts`                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                       | :heavy_minus_sign:                                                                 | The options for this request.                                                      |

### Response

**[*operations.GetAdsAssetResponse](../../pkg/models/operations/getadsassetresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListAdsAssets

Returns a list of AdsAssets. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listAdsAssets" method="get" path="/ads/{connection_id}/asset" -->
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

    res, err := s.Asset.ListAdsAssets(ctx, operations.ListAdsAssetsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsAssets != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `ctx`                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                  | :heavy_check_mark:                                                                     | The context to use for the request.                                                    |
| `request`                                                                              | [operations.ListAdsAssetsRequest](../../pkg/models/operations/listadsassetsrequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `opts`                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                           | :heavy_minus_sign:                                                                     | The options for this request.                                                          |

### Response

**[*operations.ListAdsAssetsResponse](../../pkg/models/operations/listadsassetsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchAdsAsset

Updates the AdsAsset identified by `id`. Provide the unified AdsAsset fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchAdsAsset" method="patch" path="/ads/{connection_id}/asset/{id}" example="ads_asset" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/types"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Asset.PatchAdsAsset(ctx, operations.PatchAdsAssetRequest{
        AdsAsset: shared.AdsAsset{
            CreatedAt: types.MustNewTimeFromString("2020-03-27T20:14:38.603Z"),
            Descriptions: []string{
                "incidunt terga nobis",
                "talus coma alienus",
            },
            FinalURL: unifiedgosdk.Pointer("https://distant-rosemary.org/"),
            ID: unifiedgosdk.Pointer("886bd4df-7af1-4a1b-942c-ec089b65d23f"),
            IsOrganizationLevel: unifiedgosdk.Pointer(false),
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Gibson and Sons"),
            Text: unifiedgosdk.Pointer("Shop now"),
            Type: shared.AdsAssetTypeSitelink.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2020-07-11T20:11:04.842Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsAsset != nil {
        switch res.AdsAsset.Mapped.Type {
            case shared.AdsAssetMappedTypeMapOfAny:
                // res.AdsAsset.Mapped.MapOfAny is populated
            case shared.AdsAssetMappedTypeStr:
                // res.AdsAsset.Mapped.Str is populated
            case shared.AdsAssetMappedTypeNumber:
                // res.AdsAsset.Mapped.Number is populated
            case shared.AdsAssetMappedTypeBoolean:
                // res.AdsAsset.Mapped.Boolean is populated
            case shared.AdsAssetMappedTypeArrayOfAdsAsset5:
                // res.AdsAsset.Mapped.ArrayOfAdsAsset5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `ctx`                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                  | :heavy_check_mark:                                                                     | The context to use for the request.                                                    |
| `request`                                                                              | [operations.PatchAdsAssetRequest](../../pkg/models/operations/patchadsassetrequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `opts`                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                           | :heavy_minus_sign:                                                                     | The options for this request.                                                          |

### Response

**[*operations.PatchAdsAssetResponse](../../pkg/models/operations/patchadsassetresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateAdsAsset

Updates the AdsAsset identified by `id`. Provide the unified AdsAsset fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateAdsAsset" method="put" path="/ads/{connection_id}/asset/{id}" example="ads_asset" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/types"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Asset.UpdateAdsAsset(ctx, operations.UpdateAdsAssetRequest{
        AdsAsset: shared.AdsAsset{
            CreatedAt: types.MustNewTimeFromString("2020-03-27T20:14:38.603Z"),
            Descriptions: []string{
                "incidunt terga nobis",
                "talus coma alienus",
            },
            FinalURL: unifiedgosdk.Pointer("https://distant-rosemary.org/"),
            ID: unifiedgosdk.Pointer("886bd4df-7af1-4a1b-942c-ec089b65d23f"),
            IsOrganizationLevel: unifiedgosdk.Pointer(false),
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Gibson and Sons"),
            Text: unifiedgosdk.Pointer("Shop now"),
            Type: shared.AdsAssetTypeSitelink.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2020-07-11T20:11:04.842Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsAsset != nil {
        switch res.AdsAsset.Mapped.Type {
            case shared.AdsAssetMappedTypeMapOfAny:
                // res.AdsAsset.Mapped.MapOfAny is populated
            case shared.AdsAssetMappedTypeStr:
                // res.AdsAsset.Mapped.Str is populated
            case shared.AdsAssetMappedTypeNumber:
                // res.AdsAsset.Mapped.Number is populated
            case shared.AdsAssetMappedTypeBoolean:
                // res.AdsAsset.Mapped.Boolean is populated
            case shared.AdsAssetMappedTypeArrayOfAdsAsset5:
                // res.AdsAsset.Mapped.ArrayOfAdsAsset5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.UpdateAdsAssetRequest](../../pkg/models/operations/updateadsassetrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.UpdateAdsAssetResponse](../../pkg/models/operations/updateadsassetresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |