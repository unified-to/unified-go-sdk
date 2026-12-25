# Program

## Overview

### Available Operations

* [CreateAffiliateProgram](#createaffiliateprogram) - Create a program
* [GetAffiliateProgram](#getaffiliateprogram) - Retrieve a program
* [ListAffiliatePrograms](#listaffiliateprograms) - List all programs
* [PatchAffiliateProgram](#patchaffiliateprogram) - Update a program
* [RemoveAffiliateProgram](#removeaffiliateprogram) - Remove a program
* [UpdateAffiliateProgram](#updateaffiliateprogram) - Update a program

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

    res, err := s.Program.CreateAffiliateProgram(ctx, operations.CreateAffiliateProgramRequest{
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

    res, err := s.Program.GetAffiliateProgram(ctx, operations.GetAffiliateProgramRequest{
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

    res, err := s.Program.ListAffiliatePrograms(ctx, operations.ListAffiliateProgramsRequest{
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

    res, err := s.Program.PatchAffiliateProgram(ctx, operations.PatchAffiliateProgramRequest{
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

    res, err := s.Program.RemoveAffiliateProgram(ctx, operations.RemoveAffiliateProgramRequest{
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

    res, err := s.Program.UpdateAffiliateProgram(ctx, operations.UpdateAffiliateProgramRequest{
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