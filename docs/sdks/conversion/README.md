# Conversion

## Overview

### Available Operations

* [CreateAdsConversion](#createadsconversion) - Create a conversion
* [GetAdsConversion](#getadsconversion) - Retrieve a conversion
* [GetAffiliateConversion](#getaffiliateconversion) - Retrieve a conversion
* [ListAdsConversions](#listadsconversions) - List all conversions
* [ListAffiliateConversions](#listaffiliateconversions) - List all conversions
* [PatchAdsConversion](#patchadsconversion) - Update a conversion
* [RemoveAdsConversion](#removeadsconversion) - Remove a conversion
* [UpdateAdsConversion](#updateadsconversion) - Update a conversion

## CreateAdsConversion

Creates a AdsConversion. Provide the unified AdsConversion fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsConversion.

### Example Usage

<!-- UsageSnippet language="go" operationID="createAdsConversion" method="post" path="/ads/{connection_id}/conversion" example="ads_conversion" -->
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

    res, err := s.Conversion.CreateAdsConversion(ctx, operations.CreateAdsConversionRequest{
        AdsConversion: shared.AdsConversion{
            Category: shared.AdsConversionCategoryDownload.ToPointer(),
            CountType: shared.CountTypeOne.ToPointer(),
            CreatedAt: types.MustNewTimeFromString("2023-01-11T01:33:27.791Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            DefaultValueAmount: unifiedgosdk.Pointer[float64](61.52031909348443),
            ID: unifiedgosdk.Pointer("75ce4a18-481f-45a5-9405-267706295047"),
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Phone call"),
            PostClickWindowDays: unifiedgosdk.Pointer[float64](30.0),
            PostViewWindowDays: unifiedgosdk.Pointer[float64](1.0),
            Status: shared.AdsConversionStatusActive.ToPointer(),
            Type: shared.AdsConversionTypeOther.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-10-31T10:21:14.991Z"),
            URLRules: []shared.AdsConversionURLRule{
                shared.AdsConversionURLRule{
                    MatchType: shared.MatchTypeContains,
                    Value: "thank-you",
                },
            },
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsConversion != nil {
        switch res.AdsConversion.Mapped.Type {
            case shared.AdsConversionMappedTypeMapOfAny:
                // res.AdsConversion.Mapped.MapOfAny is populated
            case shared.AdsConversionMappedTypeStr:
                // res.AdsConversion.Mapped.Str is populated
            case shared.AdsConversionMappedTypeNumber:
                // res.AdsConversion.Mapped.Number is populated
            case shared.AdsConversionMappedTypeBoolean:
                // res.AdsConversion.Mapped.Boolean is populated
            case shared.AdsConversionMappedTypeArrayOfAdsConversion5:
                // res.AdsConversion.Mapped.ArrayOfAdsConversion5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.CreateAdsConversionRequest](../../pkg/models/operations/createadsconversionrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.CreateAdsConversionResponse](../../pkg/models/operations/createadsconversionresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetAdsConversion

Retrieves a single AdsConversion by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getAdsConversion" method="get" path="/ads/{connection_id}/conversion/{id}" -->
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

    res, err := s.Conversion.GetAdsConversion(ctx, operations.GetAdsConversionRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsConversion != nil {
        switch res.AdsConversion.Mapped.Type {
            case shared.AdsConversionMappedTypeMapOfAny:
                // res.AdsConversion.Mapped.MapOfAny is populated
            case shared.AdsConversionMappedTypeStr:
                // res.AdsConversion.Mapped.Str is populated
            case shared.AdsConversionMappedTypeNumber:
                // res.AdsConversion.Mapped.Number is populated
            case shared.AdsConversionMappedTypeBoolean:
                // res.AdsConversion.Mapped.Boolean is populated
            case shared.AdsConversionMappedTypeArrayOfAdsConversion5:
                // res.AdsConversion.Mapped.ArrayOfAdsConversion5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.GetAdsConversionRequest](../../pkg/models/operations/getadsconversionrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.GetAdsConversionResponse](../../pkg/models/operations/getadsconversionresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetAffiliateConversion

Retrieves a single AffiliateConversion by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getAffiliateConversion" method="get" path="/affiliate/{connection_id}/conversion/{id}" -->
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

    res, err := s.Conversion.GetAffiliateConversion(ctx, operations.GetAffiliateConversionRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AffiliateConversion != nil {
        switch res.AffiliateConversion.Mapped.Type {
            case shared.AffiliateConversionMappedTypeMapOfAny:
                // res.AffiliateConversion.Mapped.MapOfAny is populated
            case shared.AffiliateConversionMappedTypeStr:
                // res.AffiliateConversion.Mapped.Str is populated
            case shared.AffiliateConversionMappedTypeNumber:
                // res.AffiliateConversion.Mapped.Number is populated
            case shared.AffiliateConversionMappedTypeBoolean:
                // res.AffiliateConversion.Mapped.Boolean is populated
            case shared.AffiliateConversionMappedTypeArrayOfAffiliateConversion5:
                // res.AffiliateConversion.Mapped.ArrayOfAffiliateConversion5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.GetAffiliateConversionRequest](../../pkg/models/operations/getaffiliateconversionrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.GetAffiliateConversionResponse](../../pkg/models/operations/getaffiliateconversionresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListAdsConversions

Returns a list of AdsConversions. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listAdsConversions" method="get" path="/ads/{connection_id}/conversion" -->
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

    res, err := s.Conversion.ListAdsConversions(ctx, operations.ListAdsConversionsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsConversions != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.ListAdsConversionsRequest](../../pkg/models/operations/listadsconversionsrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.ListAdsConversionsResponse](../../pkg/models/operations/listadsconversionsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListAffiliateConversions

Returns a list of AffiliateConversions. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listAffiliateConversions" method="get" path="/affiliate/{connection_id}/conversion" -->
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

    res, err := s.Conversion.ListAffiliateConversions(ctx, operations.ListAffiliateConversionsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AffiliateConversions != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                    | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                                        | :heavy_check_mark:                                                                                           | The context to use for the request.                                                                          |
| `request`                                                                                                    | [operations.ListAffiliateConversionsRequest](../../pkg/models/operations/listaffiliateconversionsrequest.md) | :heavy_check_mark:                                                                                           | The request object to use for the request.                                                                   |
| `opts`                                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                                 | :heavy_minus_sign:                                                                                           | The options for this request.                                                                                |

### Response

**[*operations.ListAffiliateConversionsResponse](../../pkg/models/operations/listaffiliateconversionsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchAdsConversion

Updates the AdsConversion identified by `id`. Provide the unified AdsConversion fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchAdsConversion" method="patch" path="/ads/{connection_id}/conversion/{id}" example="ads_conversion" -->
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

    res, err := s.Conversion.PatchAdsConversion(ctx, operations.PatchAdsConversionRequest{
        AdsConversion: shared.AdsConversion{
            Category: shared.AdsConversionCategoryDownload.ToPointer(),
            CountType: shared.CountTypeOne.ToPointer(),
            CreatedAt: types.MustNewTimeFromString("2023-01-11T01:33:27.791Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            DefaultValueAmount: unifiedgosdk.Pointer[float64](61.52031909348443),
            ID: unifiedgosdk.Pointer("7770570e-07c6-4370-95b8-4a367b384166"),
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Phone call"),
            PostClickWindowDays: unifiedgosdk.Pointer[float64](30.0),
            PostViewWindowDays: unifiedgosdk.Pointer[float64](1.0),
            Status: shared.AdsConversionStatusActive.ToPointer(),
            Type: shared.AdsConversionTypeOther.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-10-31T10:21:14.996Z"),
            URLRules: []shared.AdsConversionURLRule{
                shared.AdsConversionURLRule{
                    MatchType: shared.MatchTypeContains,
                    Value: "thank-you",
                },
            },
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsConversion != nil {
        switch res.AdsConversion.Mapped.Type {
            case shared.AdsConversionMappedTypeMapOfAny:
                // res.AdsConversion.Mapped.MapOfAny is populated
            case shared.AdsConversionMappedTypeStr:
                // res.AdsConversion.Mapped.Str is populated
            case shared.AdsConversionMappedTypeNumber:
                // res.AdsConversion.Mapped.Number is populated
            case shared.AdsConversionMappedTypeBoolean:
                // res.AdsConversion.Mapped.Boolean is populated
            case shared.AdsConversionMappedTypeArrayOfAdsConversion5:
                // res.AdsConversion.Mapped.ArrayOfAdsConversion5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.PatchAdsConversionRequest](../../pkg/models/operations/patchadsconversionrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.PatchAdsConversionResponse](../../pkg/models/operations/patchadsconversionresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveAdsConversion

Deletes the AdsConversion identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeAdsConversion" method="delete" path="/ads/{connection_id}/conversion/{id}" -->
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

    res, err := s.Conversion.RemoveAdsConversion(ctx, operations.RemoveAdsConversionRequest{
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

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.RemoveAdsConversionRequest](../../pkg/models/operations/removeadsconversionrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.RemoveAdsConversionResponse](../../pkg/models/operations/removeadsconversionresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateAdsConversion

Updates the AdsConversion identified by `id`. Provide the unified AdsConversion fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateAdsConversion" method="put" path="/ads/{connection_id}/conversion/{id}" example="ads_conversion" -->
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

    res, err := s.Conversion.UpdateAdsConversion(ctx, operations.UpdateAdsConversionRequest{
        AdsConversion: shared.AdsConversion{
            Category: shared.AdsConversionCategoryDownload.ToPointer(),
            CountType: shared.CountTypeOne.ToPointer(),
            CreatedAt: types.MustNewTimeFromString("2023-01-11T01:33:27.791Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            DefaultValueAmount: unifiedgosdk.Pointer[float64](61.52031909348443),
            ID: unifiedgosdk.Pointer("7770570e-07c6-4370-95b8-4a367b384166"),
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Phone call"),
            PostClickWindowDays: unifiedgosdk.Pointer[float64](30.0),
            PostViewWindowDays: unifiedgosdk.Pointer[float64](1.0),
            Status: shared.AdsConversionStatusActive.ToPointer(),
            Type: shared.AdsConversionTypeOther.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-10-31T10:21:14.996Z"),
            URLRules: []shared.AdsConversionURLRule{
                shared.AdsConversionURLRule{
                    MatchType: shared.MatchTypeContains,
                    Value: "thank-you",
                },
            },
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsConversion != nil {
        switch res.AdsConversion.Mapped.Type {
            case shared.AdsConversionMappedTypeMapOfAny:
                // res.AdsConversion.Mapped.MapOfAny is populated
            case shared.AdsConversionMappedTypeStr:
                // res.AdsConversion.Mapped.Str is populated
            case shared.AdsConversionMappedTypeNumber:
                // res.AdsConversion.Mapped.Number is populated
            case shared.AdsConversionMappedTypeBoolean:
                // res.AdsConversion.Mapped.Boolean is populated
            case shared.AdsConversionMappedTypeArrayOfAdsConversion5:
                // res.AdsConversion.Mapped.ArrayOfAdsConversion5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.UpdateAdsConversionRequest](../../pkg/models/operations/updateadsconversionrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.UpdateAdsConversionResponse](../../pkg/models/operations/updateadsconversionresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |