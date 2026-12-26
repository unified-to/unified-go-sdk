# Deduction

## Overview

### Available Operations

* [CreateHrisDeduction](#createhrisdeduction) - Create a deduction
* [GetHrisDeduction](#gethrisdeduction) - Retrieve a deduction
* [ListHrisDeductions](#listhrisdeductions) - List all deductions
* [PatchHrisDeduction](#patchhrisdeduction) - Update a deduction
* [RemoveHrisDeduction](#removehrisdeduction) - Remove a deduction
* [UpdateHrisDeduction](#updatehrisdeduction) - Update a deduction

## CreateHrisDeduction

Creates a HrisDeduction. Provide the unified HrisDeduction fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created HrisDeduction.

### Example Usage

<!-- UsageSnippet language="go" operationID="createHrisDeduction" method="post" path="/hris/{connection_id}/deduction" example="hris_deduction" -->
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

    res, err := s.Deduction.CreateHrisDeduction(ctx, operations.CreateHrisDeductionRequest{
        HrisDeduction: shared.HrisDeduction{
            Amount: unifiedgosdk.Pointer[float64](564.0),
            CoverageLevel: shared.HrisDeductionCoverageLevelEmployeeChild.ToPointer(),
            CreatedAt: types.MustNewTimeFromString("2020-02-05T01:46:31.384Z"),
            EmployerAmount: unifiedgosdk.Pointer[float64](80510.0),
            EmployerType: shared.EmployerTypePercentage.ToPointer(),
            Frequency: shared.HrisDeductionFrequencyOneTime.ToPointer(),
            GarnishmentType: shared.GarnishmentTypeChildSupport.ToPointer(),
            ID: unifiedgosdk.Pointer("c5e5faf0-9708-4d78-b0d2-31ad74252454"),
            IsActive: unifiedgosdk.Pointer(true),
            LoanIdentifier: unifiedgosdk.Pointer("9M6VMN15"),
            MaxAmount: unifiedgosdk.Pointer[float64](21794.0),
            Metadata: []shared.HrisMetadata{},
            Notes: unifiedgosdk.Pointer("Tepidus colligo."),
            StartAt: types.MustNewTimeFromString("2025-05-04T11:28:15.253Z"),
            Type: shared.HrisDeductionTypeFixed.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-05-01T19:43:09.591Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.HrisDeduction != nil {
        switch res.HrisDeduction.Mapped.Type {
            case shared.HrisDeductionMappedTypeMapOfAny:
                // res.HrisDeduction.Mapped.MapOfAny is populated
            case shared.HrisDeductionMappedTypeStr:
                // res.HrisDeduction.Mapped.Str is populated
            case shared.HrisDeductionMappedTypeNumber:
                // res.HrisDeduction.Mapped.Number is populated
            case shared.HrisDeductionMappedTypeBoolean:
                // res.HrisDeduction.Mapped.Boolean is populated
            case shared.HrisDeductionMappedTypeArrayOfHrisDeduction5:
                // res.HrisDeduction.Mapped.ArrayOfHrisDeduction5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.CreateHrisDeductionRequest](../../pkg/models/operations/createhrisdeductionrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.CreateHrisDeductionResponse](../../pkg/models/operations/createhrisdeductionresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetHrisDeduction

Retrieves a single HrisDeduction by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getHrisDeduction" method="get" path="/hris/{connection_id}/deduction/{id}" -->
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

    res, err := s.Deduction.GetHrisDeduction(ctx, operations.GetHrisDeductionRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.HrisDeduction != nil {
        switch res.HrisDeduction.Mapped.Type {
            case shared.HrisDeductionMappedTypeMapOfAny:
                // res.HrisDeduction.Mapped.MapOfAny is populated
            case shared.HrisDeductionMappedTypeStr:
                // res.HrisDeduction.Mapped.Str is populated
            case shared.HrisDeductionMappedTypeNumber:
                // res.HrisDeduction.Mapped.Number is populated
            case shared.HrisDeductionMappedTypeBoolean:
                // res.HrisDeduction.Mapped.Boolean is populated
            case shared.HrisDeductionMappedTypeArrayOfHrisDeduction5:
                // res.HrisDeduction.Mapped.ArrayOfHrisDeduction5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.GetHrisDeductionRequest](../../pkg/models/operations/gethrisdeductionrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.GetHrisDeductionResponse](../../pkg/models/operations/gethrisdeductionresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListHrisDeductions

Returns a list of HrisDeductions. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listHrisDeductions" method="get" path="/hris/{connection_id}/deduction" -->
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

    res, err := s.Deduction.ListHrisDeductions(ctx, operations.ListHrisDeductionsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.HrisDeductions != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.ListHrisDeductionsRequest](../../pkg/models/operations/listhrisdeductionsrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.ListHrisDeductionsResponse](../../pkg/models/operations/listhrisdeductionsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchHrisDeduction

Updates the HrisDeduction identified by `id`. Provide the unified HrisDeduction fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchHrisDeduction" method="patch" path="/hris/{connection_id}/deduction/{id}" example="hris_deduction" -->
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

    res, err := s.Deduction.PatchHrisDeduction(ctx, operations.PatchHrisDeductionRequest{
        HrisDeduction: shared.HrisDeduction{
            Amount: unifiedgosdk.Pointer[float64](564.0),
            CoverageLevel: shared.HrisDeductionCoverageLevelEmployeeChild.ToPointer(),
            CreatedAt: types.MustNewTimeFromString("2020-02-05T01:46:31.384Z"),
            EmployerAmount: unifiedgosdk.Pointer[float64](80510.0),
            EmployerType: shared.EmployerTypePercentage.ToPointer(),
            Frequency: shared.HrisDeductionFrequencyOneTime.ToPointer(),
            GarnishmentType: shared.GarnishmentTypeChildSupport.ToPointer(),
            ID: unifiedgosdk.Pointer("d1e779db-0a55-4adc-870f-54ebb54cd0a0"),
            IsActive: unifiedgosdk.Pointer(true),
            LoanIdentifier: unifiedgosdk.Pointer("9M6VMN15"),
            MaxAmount: unifiedgosdk.Pointer[float64](21794.0),
            Metadata: []shared.HrisMetadata{},
            Notes: unifiedgosdk.Pointer("Tepidus colligo."),
            StartAt: types.MustNewTimeFromString("2025-05-04T11:28:15.258Z"),
            Type: shared.HrisDeductionTypeFixed.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-05-01T19:43:09.595Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.HrisDeduction != nil {
        switch res.HrisDeduction.Mapped.Type {
            case shared.HrisDeductionMappedTypeMapOfAny:
                // res.HrisDeduction.Mapped.MapOfAny is populated
            case shared.HrisDeductionMappedTypeStr:
                // res.HrisDeduction.Mapped.Str is populated
            case shared.HrisDeductionMappedTypeNumber:
                // res.HrisDeduction.Mapped.Number is populated
            case shared.HrisDeductionMappedTypeBoolean:
                // res.HrisDeduction.Mapped.Boolean is populated
            case shared.HrisDeductionMappedTypeArrayOfHrisDeduction5:
                // res.HrisDeduction.Mapped.ArrayOfHrisDeduction5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.PatchHrisDeductionRequest](../../pkg/models/operations/patchhrisdeductionrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.PatchHrisDeductionResponse](../../pkg/models/operations/patchhrisdeductionresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveHrisDeduction

Deletes the HrisDeduction identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeHrisDeduction" method="delete" path="/hris/{connection_id}/deduction/{id}" -->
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

    res, err := s.Deduction.RemoveHrisDeduction(ctx, operations.RemoveHrisDeductionRequest{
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
| `request`                                                                                          | [operations.RemoveHrisDeductionRequest](../../pkg/models/operations/removehrisdeductionrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.RemoveHrisDeductionResponse](../../pkg/models/operations/removehrisdeductionresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateHrisDeduction

Updates the HrisDeduction identified by `id`. Provide the unified HrisDeduction fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateHrisDeduction" method="put" path="/hris/{connection_id}/deduction/{id}" example="hris_deduction" -->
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

    res, err := s.Deduction.UpdateHrisDeduction(ctx, operations.UpdateHrisDeductionRequest{
        HrisDeduction: shared.HrisDeduction{
            Amount: unifiedgosdk.Pointer[float64](564.0),
            CoverageLevel: shared.HrisDeductionCoverageLevelEmployeeChild.ToPointer(),
            CreatedAt: types.MustNewTimeFromString("2020-02-05T01:46:31.384Z"),
            EmployerAmount: unifiedgosdk.Pointer[float64](80510.0),
            EmployerType: shared.EmployerTypePercentage.ToPointer(),
            Frequency: shared.HrisDeductionFrequencyOneTime.ToPointer(),
            GarnishmentType: shared.GarnishmentTypeChildSupport.ToPointer(),
            ID: unifiedgosdk.Pointer("d1e779db-0a55-4adc-870f-54ebb54cd0a0"),
            IsActive: unifiedgosdk.Pointer(true),
            LoanIdentifier: unifiedgosdk.Pointer("9M6VMN15"),
            MaxAmount: unifiedgosdk.Pointer[float64](21794.0),
            Metadata: []shared.HrisMetadata{},
            Notes: unifiedgosdk.Pointer("Tepidus colligo."),
            StartAt: types.MustNewTimeFromString("2025-05-04T11:28:15.258Z"),
            Type: shared.HrisDeductionTypeFixed.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-05-01T19:43:09.595Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.HrisDeduction != nil {
        switch res.HrisDeduction.Mapped.Type {
            case shared.HrisDeductionMappedTypeMapOfAny:
                // res.HrisDeduction.Mapped.MapOfAny is populated
            case shared.HrisDeductionMappedTypeStr:
                // res.HrisDeduction.Mapped.Str is populated
            case shared.HrisDeductionMappedTypeNumber:
                // res.HrisDeduction.Mapped.Number is populated
            case shared.HrisDeductionMappedTypeBoolean:
                // res.HrisDeduction.Mapped.Boolean is populated
            case shared.HrisDeductionMappedTypeArrayOfHrisDeduction5:
                // res.HrisDeduction.Mapped.ArrayOfHrisDeduction5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.UpdateHrisDeductionRequest](../../pkg/models/operations/updatehrisdeductionrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.UpdateHrisDeductionResponse](../../pkg/models/operations/updatehrisdeductionresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |