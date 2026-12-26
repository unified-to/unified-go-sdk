# Audience

## Overview

### Available Operations

* [CreateAdsAudience](#createadsaudience) - Create an audience
* [GetAdsAudience](#getadsaudience) - Retrieve an audience
* [ListAdsAudiences](#listadsaudiences) - List all audiences
* [PatchAdsAudience](#patchadsaudience) - Update an audience
* [RemoveAdsAudience](#removeadsaudience) - Remove an audience
* [UpdateAdsAudience](#updateadsaudience) - Update an audience

## CreateAdsAudience

Creates a AdsAudience. Provide the unified AdsAudience fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsAudience.

### Example Usage

<!-- UsageSnippet language="go" operationID="createAdsAudience" method="post" path="/ads/{connection_id}/audience" example="ads_audience" -->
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

    res, err := s.Audience.CreateAdsAudience(ctx, operations.CreateAdsAudienceRequest{
        AdsAudience: shared.AdsAudience{
            CreatedAt: types.MustNewTimeFromString("2023-11-10T10:18:59.315Z"),
            ID: unifiedgosdk.Pointer("ad3a35cb-5488-4051-aaec-d93ee7850a64"),
            IsReadOnly: unifiedgosdk.Pointer(false),
            MatchRatePercent: unifiedgosdk.Pointer[float64](32.0),
            MembershipDurationDays: unifiedgosdk.Pointer[float64](30.0),
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Customers"),
            Size: unifiedgosdk.Pointer[float64](352652.0),
            Status: shared.AdsAudienceStatusActive.ToPointer(),
            Type: shared.AdsAudienceTypeLookalike.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-09-22T19:38:20.332Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsAudience != nil {
        switch res.AdsAudience.Mapped.Type {
            case shared.AdsAudienceMappedTypeMapOfAny:
                // res.AdsAudience.Mapped.MapOfAny is populated
            case shared.AdsAudienceMappedTypeStr:
                // res.AdsAudience.Mapped.Str is populated
            case shared.AdsAudienceMappedTypeNumber:
                // res.AdsAudience.Mapped.Number is populated
            case shared.AdsAudienceMappedTypeBoolean:
                // res.AdsAudience.Mapped.Boolean is populated
            case shared.AdsAudienceMappedTypeArrayOfAdsAudience5:
                // res.AdsAudience.Mapped.ArrayOfAdsAudience5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.CreateAdsAudienceRequest](../../pkg/models/operations/createadsaudiencerequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.CreateAdsAudienceResponse](../../pkg/models/operations/createadsaudienceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetAdsAudience

Retrieves a single AdsAudience by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getAdsAudience" method="get" path="/ads/{connection_id}/audience/{id}" -->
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

    res, err := s.Audience.GetAdsAudience(ctx, operations.GetAdsAudienceRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsAudience != nil {
        switch res.AdsAudience.Mapped.Type {
            case shared.AdsAudienceMappedTypeMapOfAny:
                // res.AdsAudience.Mapped.MapOfAny is populated
            case shared.AdsAudienceMappedTypeStr:
                // res.AdsAudience.Mapped.Str is populated
            case shared.AdsAudienceMappedTypeNumber:
                // res.AdsAudience.Mapped.Number is populated
            case shared.AdsAudienceMappedTypeBoolean:
                // res.AdsAudience.Mapped.Boolean is populated
            case shared.AdsAudienceMappedTypeArrayOfAdsAudience5:
                // res.AdsAudience.Mapped.ArrayOfAdsAudience5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.GetAdsAudienceRequest](../../pkg/models/operations/getadsaudiencerequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.GetAdsAudienceResponse](../../pkg/models/operations/getadsaudienceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListAdsAudiences

Returns a list of AdsAudiences. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listAdsAudiences" method="get" path="/ads/{connection_id}/audience" -->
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

    res, err := s.Audience.ListAdsAudiences(ctx, operations.ListAdsAudiencesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsAudiences != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.ListAdsAudiencesRequest](../../pkg/models/operations/listadsaudiencesrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.ListAdsAudiencesResponse](../../pkg/models/operations/listadsaudiencesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchAdsAudience

Updates the AdsAudience identified by `id`. Provide the unified AdsAudience fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchAdsAudience" method="patch" path="/ads/{connection_id}/audience/{id}" example="ads_audience" -->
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

    res, err := s.Audience.PatchAdsAudience(ctx, operations.PatchAdsAudienceRequest{
        AdsAudience: shared.AdsAudience{
            CreatedAt: types.MustNewTimeFromString("2023-11-10T10:18:59.315Z"),
            ID: unifiedgosdk.Pointer("30c22538-8d19-4726-8aaf-fccdb8bdc5d2"),
            IsReadOnly: unifiedgosdk.Pointer(false),
            MatchRatePercent: unifiedgosdk.Pointer[float64](32.0),
            MembershipDurationDays: unifiedgosdk.Pointer[float64](30.0),
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Customers"),
            Size: unifiedgosdk.Pointer[float64](352652.0),
            Status: shared.AdsAudienceStatusActive.ToPointer(),
            Type: shared.AdsAudienceTypeLookalike.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-09-22T19:38:20.347Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsAudience != nil {
        switch res.AdsAudience.Mapped.Type {
            case shared.AdsAudienceMappedTypeMapOfAny:
                // res.AdsAudience.Mapped.MapOfAny is populated
            case shared.AdsAudienceMappedTypeStr:
                // res.AdsAudience.Mapped.Str is populated
            case shared.AdsAudienceMappedTypeNumber:
                // res.AdsAudience.Mapped.Number is populated
            case shared.AdsAudienceMappedTypeBoolean:
                // res.AdsAudience.Mapped.Boolean is populated
            case shared.AdsAudienceMappedTypeArrayOfAdsAudience5:
                // res.AdsAudience.Mapped.ArrayOfAdsAudience5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.PatchAdsAudienceRequest](../../pkg/models/operations/patchadsaudiencerequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.PatchAdsAudienceResponse](../../pkg/models/operations/patchadsaudienceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveAdsAudience

Deletes the AdsAudience identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeAdsAudience" method="delete" path="/ads/{connection_id}/audience/{id}" -->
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

    res, err := s.Audience.RemoveAdsAudience(ctx, operations.RemoveAdsAudienceRequest{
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

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.RemoveAdsAudienceRequest](../../pkg/models/operations/removeadsaudiencerequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.RemoveAdsAudienceResponse](../../pkg/models/operations/removeadsaudienceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateAdsAudience

Updates the AdsAudience identified by `id`. Provide the unified AdsAudience fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateAdsAudience" method="put" path="/ads/{connection_id}/audience/{id}" example="ads_audience" -->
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

    res, err := s.Audience.UpdateAdsAudience(ctx, operations.UpdateAdsAudienceRequest{
        AdsAudience: shared.AdsAudience{
            CreatedAt: types.MustNewTimeFromString("2023-11-10T10:18:59.315Z"),
            ID: unifiedgosdk.Pointer("30c22538-8d19-4726-8aaf-fccdb8bdc5d2"),
            IsReadOnly: unifiedgosdk.Pointer(false),
            MatchRatePercent: unifiedgosdk.Pointer[float64](32.0),
            MembershipDurationDays: unifiedgosdk.Pointer[float64](30.0),
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Customers"),
            Size: unifiedgosdk.Pointer[float64](352652.0),
            Status: shared.AdsAudienceStatusActive.ToPointer(),
            Type: shared.AdsAudienceTypeLookalike.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-09-22T19:38:20.347Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsAudience != nil {
        switch res.AdsAudience.Mapped.Type {
            case shared.AdsAudienceMappedTypeMapOfAny:
                // res.AdsAudience.Mapped.MapOfAny is populated
            case shared.AdsAudienceMappedTypeStr:
                // res.AdsAudience.Mapped.Str is populated
            case shared.AdsAudienceMappedTypeNumber:
                // res.AdsAudience.Mapped.Number is populated
            case shared.AdsAudienceMappedTypeBoolean:
                // res.AdsAudience.Mapped.Boolean is populated
            case shared.AdsAudienceMappedTypeArrayOfAdsAudience5:
                // res.AdsAudience.Mapped.ArrayOfAdsAudience5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.UpdateAdsAudienceRequest](../../pkg/models/operations/updateadsaudiencerequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.UpdateAdsAudienceResponse](../../pkg/models/operations/updateadsaudienceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |