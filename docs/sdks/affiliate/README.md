# Affiliate

## Overview

### Available Operations

* [CreateAffiliatePartner](#createaffiliatepartner) - Create a partner
* [CreateAffiliateProgram](#createaffiliateprogram) - Create a program
* [GetAffiliateConversion](#getaffiliateconversion) - Retrieve a conversion
* [GetAffiliatePartner](#getaffiliatepartner) - Retrieve a partner
* [GetAffiliateProgram](#getaffiliateprogram) - Retrieve a program
* [ListAffiliateConversions](#listaffiliateconversions) - List all conversions
* [ListAffiliatePartners](#listaffiliatepartners) - List all partners
* [ListAffiliatePrograms](#listaffiliateprograms) - List all programs
* [ListAffiliateReports](#listaffiliatereports) - List all reports
* [PatchAffiliatePartner](#patchaffiliatepartner) - Update a partner
* [PatchAffiliateProgram](#patchaffiliateprogram) - Update a program
* [RemoveAffiliatePartner](#removeaffiliatepartner) - Remove a partner
* [RemoveAffiliateProgram](#removeaffiliateprogram) - Remove a program
* [UpdateAffiliatePartner](#updateaffiliatepartner) - Update a partner
* [UpdateAffiliateProgram](#updateaffiliateprogram) - Update a program

## CreateAffiliatePartner

Creates a AffiliatePartner. Provide the unified AffiliatePartner fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AffiliatePartner.

### Example Usage

<!-- UsageSnippet language="go" operationID="createAffiliatePartner" method="post" path="/affiliate/{connection_id}/partner" example="affiliate_partner" -->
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

    res, err := s.Affiliate.CreateAffiliatePartner(ctx, operations.CreateAffiliatePartnerRequest{
        AffiliatePartner: shared.AffiliatePartner{
            AvatarURL: unifiedgosdk.Pointer("https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/55.jpg"),
            CreatedAt: types.MustNewTimeFromString("2020-05-07T10:20:02.883Z"),
            Description: unifiedgosdk.Pointer("Vaco corrumpo deleo censura soleo defaeco stillicidium eligendi."),
            HasCollaborated: unifiedgosdk.Pointer(false),
            ID: unifiedgosdk.Pointer("bd9f94e9-47ae-40d0-9dab-e6e6735a22a8"),
            Metadata: []shared.AffiliateMetadata{},
            Metrics: []shared.AffiliateMetric{
                shared.AffiliateMetric{
                    Type: shared.AffiliateMetricTypeFollowers.ToPointer(),
                    Value: unifiedgosdk.Pointer[float64](1077486.0),
                },
                shared.AffiliateMetric{
                    Currency: unifiedgosdk.Pointer("USD"),
                    Type: shared.AffiliateMetricTypeRevenue.ToPointer(),
                    Value: unifiedgosdk.Pointer[float64](8212.79),
                },
                shared.AffiliateMetric{
                    Type: shared.AffiliateMetricTypeUnitsSold.ToPointer(),
                    Value: unifiedgosdk.Pointer[float64](25160.0),
                },
                shared.AffiliateMetric{
                    Type: shared.AffiliateMetricTypeEngagementRate.ToPointer(),
                    Value: unifiedgosdk.Pointer[float64](13.37),
                },
            },
            Name: unifiedgosdk.Pointer("Harry Schumm"),
            Region: unifiedgosdk.Pointer("VN"),
            UpdatedAt: types.MustNewTimeFromString("2024-09-06T03:17:54.383Z"),
            Username: unifiedgosdk.Pointer("harry.grant"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AffiliatePartner != nil {
        switch res.AffiliatePartner.Mapped.Type {
            case shared.AffiliatePartnerMappedTypeMapOfAny:
                // res.AffiliatePartner.Mapped.MapOfAny is populated
            case shared.AffiliatePartnerMappedTypeStr:
                // res.AffiliatePartner.Mapped.Str is populated
            case shared.AffiliatePartnerMappedTypeNumber:
                // res.AffiliatePartner.Mapped.Number is populated
            case shared.AffiliatePartnerMappedTypeBoolean:
                // res.AffiliatePartner.Mapped.Boolean is populated
            case shared.AffiliatePartnerMappedTypeArrayOfAffiliatePartner5:
                // res.AffiliatePartner.Mapped.ArrayOfAffiliatePartner5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.CreateAffiliatePartnerRequest](../../pkg/models/operations/createaffiliatepartnerrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.CreateAffiliatePartnerResponse](../../pkg/models/operations/createaffiliatepartnerresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreateAffiliateProgram

Creates a AffiliateProgram. Provide the unified AffiliateProgram fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AffiliateProgram.

### Example Usage

<!-- UsageSnippet language="go" operationID="createAffiliateProgram" method="post" path="/affiliate/{connection_id}/program" example="affiliate_program" -->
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

    res, err := s.Affiliate.CreateAffiliateProgram(ctx, operations.CreateAffiliateProgramRequest{
        AffiliateProgram: shared.AffiliateProgram{
            CommissionRate: unifiedgosdk.Pointer[float64](23.1),
            CreatedAt: types.MustNewTimeFromString("2022-01-28T02:01:16.336Z"),
            Description: unifiedgosdk.Pointer("Summopere acervus triumphus est necessitatibus."),
            EndAt: types.MustNewTimeFromString("2025-04-02T12:05:33.585Z"),
            HasFreeSample: unifiedgosdk.Pointer(true),
            ID: unifiedgosdk.Pointer("abfe624c-de08-49b4-b76d-22def7fb6a41"),
            ItemIds: []string{},
            Metadata: []shared.AffiliateMetadata{},
            Metrics: []shared.AffiliateMetric{
                shared.AffiliateMetric{
                    Type: shared.AffiliateMetricTypeInvitedPartners.ToPointer(),
                    Value: unifiedgosdk.Pointer[float64](0.0),
                },
                shared.AffiliateMetric{
                    Type: shared.AffiliateMetricTypeProducts.ToPointer(),
                    Value: unifiedgosdk.Pointer[float64](0.0),
                },
            },
            Name: unifiedgosdk.Pointer("Handcrafted Baby collaboration"),
            PartnerIds: []string{},
            StartAt: types.MustNewTimeFromString("2025-03-14T15:38:28.452Z"),
            Status: shared.AffiliateProgramStatusActive.ToPointer(),
            Type: shared.AffiliateProgramTypeOther.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-08-04T14:21:08.372Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AffiliateProgram != nil {
        switch res.AffiliateProgram.Mapped.Type {
            case shared.AffiliateProgramMappedTypeMapOfAny:
                // res.AffiliateProgram.Mapped.MapOfAny is populated
            case shared.AffiliateProgramMappedTypeStr:
                // res.AffiliateProgram.Mapped.Str is populated
            case shared.AffiliateProgramMappedTypeNumber:
                // res.AffiliateProgram.Mapped.Number is populated
            case shared.AffiliateProgramMappedTypeBoolean:
                // res.AffiliateProgram.Mapped.Boolean is populated
            case shared.AffiliateProgramMappedTypeArrayOfAffiliateProgram5:
                // res.AffiliateProgram.Mapped.ArrayOfAffiliateProgram5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.CreateAffiliateProgramRequest](../../pkg/models/operations/createaffiliateprogramrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.CreateAffiliateProgramResponse](../../pkg/models/operations/createaffiliateprogramresponse.md), error**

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

    res, err := s.Affiliate.GetAffiliateConversion(ctx, operations.GetAffiliateConversionRequest{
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

## GetAffiliatePartner

Retrieves a single AffiliatePartner by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getAffiliatePartner" method="get" path="/affiliate/{connection_id}/partner/{id}" -->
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

    res, err := s.Affiliate.GetAffiliatePartner(ctx, operations.GetAffiliatePartnerRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AffiliatePartner != nil {
        switch res.AffiliatePartner.Mapped.Type {
            case shared.AffiliatePartnerMappedTypeMapOfAny:
                // res.AffiliatePartner.Mapped.MapOfAny is populated
            case shared.AffiliatePartnerMappedTypeStr:
                // res.AffiliatePartner.Mapped.Str is populated
            case shared.AffiliatePartnerMappedTypeNumber:
                // res.AffiliatePartner.Mapped.Number is populated
            case shared.AffiliatePartnerMappedTypeBoolean:
                // res.AffiliatePartner.Mapped.Boolean is populated
            case shared.AffiliatePartnerMappedTypeArrayOfAffiliatePartner5:
                // res.AffiliatePartner.Mapped.ArrayOfAffiliatePartner5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.GetAffiliatePartnerRequest](../../pkg/models/operations/getaffiliatepartnerrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.GetAffiliatePartnerResponse](../../pkg/models/operations/getaffiliatepartnerresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetAffiliateProgram

Retrieves a single AffiliateProgram by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getAffiliateProgram" method="get" path="/affiliate/{connection_id}/program/{id}" -->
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

    res, err := s.Affiliate.GetAffiliateProgram(ctx, operations.GetAffiliateProgramRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AffiliateProgram != nil {
        switch res.AffiliateProgram.Mapped.Type {
            case shared.AffiliateProgramMappedTypeMapOfAny:
                // res.AffiliateProgram.Mapped.MapOfAny is populated
            case shared.AffiliateProgramMappedTypeStr:
                // res.AffiliateProgram.Mapped.Str is populated
            case shared.AffiliateProgramMappedTypeNumber:
                // res.AffiliateProgram.Mapped.Number is populated
            case shared.AffiliateProgramMappedTypeBoolean:
                // res.AffiliateProgram.Mapped.Boolean is populated
            case shared.AffiliateProgramMappedTypeArrayOfAffiliateProgram5:
                // res.AffiliateProgram.Mapped.ArrayOfAffiliateProgram5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.GetAffiliateProgramRequest](../../pkg/models/operations/getaffiliateprogramrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.GetAffiliateProgramResponse](../../pkg/models/operations/getaffiliateprogramresponse.md), error**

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

    res, err := s.Affiliate.ListAffiliateConversions(ctx, operations.ListAffiliateConversionsRequest{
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

## ListAffiliatePartners

Returns a list of AffiliatePartners. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listAffiliatePartners" method="get" path="/affiliate/{connection_id}/partner" -->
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

    res, err := s.Affiliate.ListAffiliatePartners(ctx, operations.ListAffiliatePartnersRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AffiliatePartners != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.ListAffiliatePartnersRequest](../../pkg/models/operations/listaffiliatepartnersrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.ListAffiliatePartnersResponse](../../pkg/models/operations/listaffiliatepartnersresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListAffiliatePrograms

Returns a list of AffiliatePrograms. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listAffiliatePrograms" method="get" path="/affiliate/{connection_id}/program" -->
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

    res, err := s.Affiliate.ListAffiliatePrograms(ctx, operations.ListAffiliateProgramsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AffiliatePrograms != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.ListAffiliateProgramsRequest](../../pkg/models/operations/listaffiliateprogramsrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.ListAffiliateProgramsResponse](../../pkg/models/operations/listaffiliateprogramsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListAffiliateReports

Returns a list of AffiliateReports. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listAffiliateReports" method="get" path="/affiliate/{connection_id}/report" -->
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

    res, err := s.Affiliate.ListAffiliateReports(ctx, operations.ListAffiliateReportsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AffiliateReports != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.ListAffiliateReportsRequest](../../pkg/models/operations/listaffiliatereportsrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.ListAffiliateReportsResponse](../../pkg/models/operations/listaffiliatereportsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchAffiliatePartner

Updates the AffiliatePartner identified by `id`. Provide the unified AffiliatePartner fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchAffiliatePartner" method="patch" path="/affiliate/{connection_id}/partner/{id}" example="affiliate_partner" -->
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

    res, err := s.Affiliate.PatchAffiliatePartner(ctx, operations.PatchAffiliatePartnerRequest{
        AffiliatePartner: shared.AffiliatePartner{
            AvatarURL: unifiedgosdk.Pointer("https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/55.jpg"),
            CreatedAt: types.MustNewTimeFromString("2020-05-07T10:20:02.883Z"),
            Description: unifiedgosdk.Pointer("Vaco corrumpo deleo censura soleo defaeco stillicidium eligendi."),
            HasCollaborated: unifiedgosdk.Pointer(false),
            ID: unifiedgosdk.Pointer("79fde1c8-1ef0-4f45-86a5-6fecd4f1b574"),
            Metadata: []shared.AffiliateMetadata{},
            Metrics: []shared.AffiliateMetric{
                shared.AffiliateMetric{
                    Type: shared.AffiliateMetricTypeFollowers.ToPointer(),
                    Value: unifiedgosdk.Pointer[float64](1077486.0),
                },
                shared.AffiliateMetric{
                    Currency: unifiedgosdk.Pointer("USD"),
                    Type: shared.AffiliateMetricTypeRevenue.ToPointer(),
                    Value: unifiedgosdk.Pointer[float64](8212.79),
                },
                shared.AffiliateMetric{
                    Type: shared.AffiliateMetricTypeUnitsSold.ToPointer(),
                    Value: unifiedgosdk.Pointer[float64](25160.0),
                },
                shared.AffiliateMetric{
                    Type: shared.AffiliateMetricTypeEngagementRate.ToPointer(),
                    Value: unifiedgosdk.Pointer[float64](13.37),
                },
            },
            Name: unifiedgosdk.Pointer("Harry Schumm"),
            Region: unifiedgosdk.Pointer("VN"),
            UpdatedAt: types.MustNewTimeFromString("2024-09-06T03:17:54.387Z"),
            Username: unifiedgosdk.Pointer("harry.grant"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AffiliatePartner != nil {
        switch res.AffiliatePartner.Mapped.Type {
            case shared.AffiliatePartnerMappedTypeMapOfAny:
                // res.AffiliatePartner.Mapped.MapOfAny is populated
            case shared.AffiliatePartnerMappedTypeStr:
                // res.AffiliatePartner.Mapped.Str is populated
            case shared.AffiliatePartnerMappedTypeNumber:
                // res.AffiliatePartner.Mapped.Number is populated
            case shared.AffiliatePartnerMappedTypeBoolean:
                // res.AffiliatePartner.Mapped.Boolean is populated
            case shared.AffiliatePartnerMappedTypeArrayOfAffiliatePartner5:
                // res.AffiliatePartner.Mapped.ArrayOfAffiliatePartner5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.PatchAffiliatePartnerRequest](../../pkg/models/operations/patchaffiliatepartnerrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.PatchAffiliatePartnerResponse](../../pkg/models/operations/patchaffiliatepartnerresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchAffiliateProgram

Updates the AffiliateProgram identified by `id`. Provide the unified AffiliateProgram fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchAffiliateProgram" method="patch" path="/affiliate/{connection_id}/program/{id}" example="affiliate_program" -->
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

    res, err := s.Affiliate.PatchAffiliateProgram(ctx, operations.PatchAffiliateProgramRequest{
        AffiliateProgram: shared.AffiliateProgram{
            CommissionRate: unifiedgosdk.Pointer[float64](23.1),
            CreatedAt: types.MustNewTimeFromString("2022-01-28T02:01:16.336Z"),
            Description: unifiedgosdk.Pointer("Summopere acervus triumphus est necessitatibus."),
            EndAt: types.MustNewTimeFromString("2025-04-02T12:05:33.592Z"),
            HasFreeSample: unifiedgosdk.Pointer(true),
            ID: unifiedgosdk.Pointer("b3ca968c-c1f9-42ce-8922-56be64d5762b"),
            ItemIds: []string{},
            Metadata: []shared.AffiliateMetadata{},
            Metrics: []shared.AffiliateMetric{
                shared.AffiliateMetric{
                    Type: shared.AffiliateMetricTypeInvitedPartners.ToPointer(),
                    Value: unifiedgosdk.Pointer[float64](0.0),
                },
                shared.AffiliateMetric{
                    Type: shared.AffiliateMetricTypeProducts.ToPointer(),
                    Value: unifiedgosdk.Pointer[float64](0.0),
                },
            },
            Name: unifiedgosdk.Pointer("Handcrafted Baby collaboration"),
            PartnerIds: []string{},
            StartAt: types.MustNewTimeFromString("2025-03-14T15:38:28.459Z"),
            Status: shared.AffiliateProgramStatusActive.ToPointer(),
            Type: shared.AffiliateProgramTypeOther.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-08-04T14:21:08.382Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AffiliateProgram != nil {
        switch res.AffiliateProgram.Mapped.Type {
            case shared.AffiliateProgramMappedTypeMapOfAny:
                // res.AffiliateProgram.Mapped.MapOfAny is populated
            case shared.AffiliateProgramMappedTypeStr:
                // res.AffiliateProgram.Mapped.Str is populated
            case shared.AffiliateProgramMappedTypeNumber:
                // res.AffiliateProgram.Mapped.Number is populated
            case shared.AffiliateProgramMappedTypeBoolean:
                // res.AffiliateProgram.Mapped.Boolean is populated
            case shared.AffiliateProgramMappedTypeArrayOfAffiliateProgram5:
                // res.AffiliateProgram.Mapped.ArrayOfAffiliateProgram5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.PatchAffiliateProgramRequest](../../pkg/models/operations/patchaffiliateprogramrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.PatchAffiliateProgramResponse](../../pkg/models/operations/patchaffiliateprogramresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveAffiliatePartner

Deletes the AffiliatePartner identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeAffiliatePartner" method="delete" path="/affiliate/{connection_id}/partner/{id}" -->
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

    res, err := s.Affiliate.RemoveAffiliatePartner(ctx, operations.RemoveAffiliatePartnerRequest{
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

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.RemoveAffiliatePartnerRequest](../../pkg/models/operations/removeaffiliatepartnerrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.RemoveAffiliatePartnerResponse](../../pkg/models/operations/removeaffiliatepartnerresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveAffiliateProgram

Deletes the AffiliateProgram identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeAffiliateProgram" method="delete" path="/affiliate/{connection_id}/program/{id}" -->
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

    res, err := s.Affiliate.RemoveAffiliateProgram(ctx, operations.RemoveAffiliateProgramRequest{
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

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.RemoveAffiliateProgramRequest](../../pkg/models/operations/removeaffiliateprogramrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.RemoveAffiliateProgramResponse](../../pkg/models/operations/removeaffiliateprogramresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateAffiliatePartner

Updates the AffiliatePartner identified by `id`. Provide the unified AffiliatePartner fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateAffiliatePartner" method="put" path="/affiliate/{connection_id}/partner/{id}" example="affiliate_partner" -->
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

    res, err := s.Affiliate.UpdateAffiliatePartner(ctx, operations.UpdateAffiliatePartnerRequest{
        AffiliatePartner: shared.AffiliatePartner{
            AvatarURL: unifiedgosdk.Pointer("https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/55.jpg"),
            CreatedAt: types.MustNewTimeFromString("2020-05-07T10:20:02.883Z"),
            Description: unifiedgosdk.Pointer("Vaco corrumpo deleo censura soleo defaeco stillicidium eligendi."),
            HasCollaborated: unifiedgosdk.Pointer(false),
            ID: unifiedgosdk.Pointer("79fde1c8-1ef0-4f45-86a5-6fecd4f1b574"),
            Metadata: []shared.AffiliateMetadata{},
            Metrics: []shared.AffiliateMetric{
                shared.AffiliateMetric{
                    Type: shared.AffiliateMetricTypeFollowers.ToPointer(),
                    Value: unifiedgosdk.Pointer[float64](1077486.0),
                },
                shared.AffiliateMetric{
                    Currency: unifiedgosdk.Pointer("USD"),
                    Type: shared.AffiliateMetricTypeRevenue.ToPointer(),
                    Value: unifiedgosdk.Pointer[float64](8212.79),
                },
                shared.AffiliateMetric{
                    Type: shared.AffiliateMetricTypeUnitsSold.ToPointer(),
                    Value: unifiedgosdk.Pointer[float64](25160.0),
                },
                shared.AffiliateMetric{
                    Type: shared.AffiliateMetricTypeEngagementRate.ToPointer(),
                    Value: unifiedgosdk.Pointer[float64](13.37),
                },
            },
            Name: unifiedgosdk.Pointer("Harry Schumm"),
            Region: unifiedgosdk.Pointer("VN"),
            UpdatedAt: types.MustNewTimeFromString("2024-09-06T03:17:54.387Z"),
            Username: unifiedgosdk.Pointer("harry.grant"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AffiliatePartner != nil {
        switch res.AffiliatePartner.Mapped.Type {
            case shared.AffiliatePartnerMappedTypeMapOfAny:
                // res.AffiliatePartner.Mapped.MapOfAny is populated
            case shared.AffiliatePartnerMappedTypeStr:
                // res.AffiliatePartner.Mapped.Str is populated
            case shared.AffiliatePartnerMappedTypeNumber:
                // res.AffiliatePartner.Mapped.Number is populated
            case shared.AffiliatePartnerMappedTypeBoolean:
                // res.AffiliatePartner.Mapped.Boolean is populated
            case shared.AffiliatePartnerMappedTypeArrayOfAffiliatePartner5:
                // res.AffiliatePartner.Mapped.ArrayOfAffiliatePartner5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.UpdateAffiliatePartnerRequest](../../pkg/models/operations/updateaffiliatepartnerrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.UpdateAffiliatePartnerResponse](../../pkg/models/operations/updateaffiliatepartnerresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateAffiliateProgram

Updates the AffiliateProgram identified by `id`. Provide the unified AffiliateProgram fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateAffiliateProgram" method="put" path="/affiliate/{connection_id}/program/{id}" example="affiliate_program" -->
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

    res, err := s.Affiliate.UpdateAffiliateProgram(ctx, operations.UpdateAffiliateProgramRequest{
        AffiliateProgram: shared.AffiliateProgram{
            CommissionRate: unifiedgosdk.Pointer[float64](23.1),
            CreatedAt: types.MustNewTimeFromString("2022-01-28T02:01:16.336Z"),
            Description: unifiedgosdk.Pointer("Summopere acervus triumphus est necessitatibus."),
            EndAt: types.MustNewTimeFromString("2025-04-02T12:05:33.592Z"),
            HasFreeSample: unifiedgosdk.Pointer(true),
            ID: unifiedgosdk.Pointer("b3ca968c-c1f9-42ce-8922-56be64d5762b"),
            ItemIds: []string{},
            Metadata: []shared.AffiliateMetadata{},
            Metrics: []shared.AffiliateMetric{
                shared.AffiliateMetric{
                    Type: shared.AffiliateMetricTypeInvitedPartners.ToPointer(),
                    Value: unifiedgosdk.Pointer[float64](0.0),
                },
                shared.AffiliateMetric{
                    Type: shared.AffiliateMetricTypeProducts.ToPointer(),
                    Value: unifiedgosdk.Pointer[float64](0.0),
                },
            },
            Name: unifiedgosdk.Pointer("Handcrafted Baby collaboration"),
            PartnerIds: []string{},
            StartAt: types.MustNewTimeFromString("2025-03-14T15:38:28.459Z"),
            Status: shared.AffiliateProgramStatusActive.ToPointer(),
            Type: shared.AffiliateProgramTypeOther.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-08-04T14:21:08.382Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AffiliateProgram != nil {
        switch res.AffiliateProgram.Mapped.Type {
            case shared.AffiliateProgramMappedTypeMapOfAny:
                // res.AffiliateProgram.Mapped.MapOfAny is populated
            case shared.AffiliateProgramMappedTypeStr:
                // res.AffiliateProgram.Mapped.Str is populated
            case shared.AffiliateProgramMappedTypeNumber:
                // res.AffiliateProgram.Mapped.Number is populated
            case shared.AffiliateProgramMappedTypeBoolean:
                // res.AffiliateProgram.Mapped.Boolean is populated
            case shared.AffiliateProgramMappedTypeArrayOfAffiliateProgram5:
                // res.AffiliateProgram.Mapped.ArrayOfAffiliateProgram5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.UpdateAffiliateProgramRequest](../../pkg/models/operations/updateaffiliateprogramrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.UpdateAffiliateProgramResponse](../../pkg/models/operations/updateaffiliateprogramresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |