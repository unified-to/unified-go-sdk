# Partner

## Overview

### Available Operations

* [CreateAffiliatePartner](#createaffiliatepartner) - Create a partner
* [GetAffiliatePartner](#getaffiliatepartner) - Retrieve a partner
* [ListAffiliatePartners](#listaffiliatepartners) - List all partners
* [PatchAffiliatePartner](#patchaffiliatepartner) - Update a partner
* [RemoveAffiliatePartner](#removeaffiliatepartner) - Remove a partner
* [UpdateAffiliatePartner](#updateaffiliatepartner) - Update a partner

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

    res, err := s.Partner.CreateAffiliatePartner(ctx, operations.CreateAffiliatePartnerRequest{
        AffiliatePartner: shared.AffiliatePartner{
            AvatarURL: unifiedgosdk.Pointer("https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/55.jpg"),
            CreatedAt: types.MustNewTimeFromString("2020-05-07T10:20:02.883Z"),
            Description: unifiedgosdk.Pointer("Vaco corrumpo deleo censura soleo defaeco stillicidium eligendi."),
            HasCollaborated: unifiedgosdk.Pointer(false),
            ID: unifiedgosdk.Pointer("1b063cb0-33c1-44a6-bc54-1ed7fd5cfa18"),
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
            UpdatedAt: types.MustNewTimeFromString("2024-09-06T18:20:04.701Z"),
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

    res, err := s.Partner.GetAffiliatePartner(ctx, operations.GetAffiliatePartnerRequest{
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

    res, err := s.Partner.ListAffiliatePartners(ctx, operations.ListAffiliatePartnersRequest{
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

    res, err := s.Partner.PatchAffiliatePartner(ctx, operations.PatchAffiliatePartnerRequest{
        AffiliatePartner: shared.AffiliatePartner{
            AvatarURL: unifiedgosdk.Pointer("https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/55.jpg"),
            CreatedAt: types.MustNewTimeFromString("2020-05-07T10:20:02.883Z"),
            Description: unifiedgosdk.Pointer("Vaco corrumpo deleo censura soleo defaeco stillicidium eligendi."),
            HasCollaborated: unifiedgosdk.Pointer(false),
            ID: unifiedgosdk.Pointer("f1315628-2e25-41bf-8ecc-6d5e3a401a5f"),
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
            UpdatedAt: types.MustNewTimeFromString("2024-09-06T18:20:04.707Z"),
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

    res, err := s.Partner.RemoveAffiliatePartner(ctx, operations.RemoveAffiliatePartnerRequest{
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

    res, err := s.Partner.UpdateAffiliatePartner(ctx, operations.UpdateAffiliatePartnerRequest{
        AffiliatePartner: shared.AffiliatePartner{
            AvatarURL: unifiedgosdk.Pointer("https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/55.jpg"),
            CreatedAt: types.MustNewTimeFromString("2020-05-07T10:20:02.883Z"),
            Description: unifiedgosdk.Pointer("Vaco corrumpo deleo censura soleo defaeco stillicidium eligendi."),
            HasCollaborated: unifiedgosdk.Pointer(false),
            ID: unifiedgosdk.Pointer("f1315628-2e25-41bf-8ecc-6d5e3a401a5f"),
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
            UpdatedAt: types.MustNewTimeFromString("2024-09-06T18:20:04.707Z"),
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