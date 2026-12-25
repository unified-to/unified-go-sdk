# Charge

## Overview

### Available Operations

* [CreatePropertyCharge](#createpropertycharge) - Create a charge
* [GetPropertyCharge](#getpropertycharge) - Retrieve a charge
* [ListPropertyCharges](#listpropertycharges) - List all charges
* [PatchPropertyCharge](#patchpropertycharge) - Update a charge
* [RemovePropertyCharge](#removepropertycharge) - Remove a charge
* [UpdatePropertyCharge](#updatepropertycharge) - Update a charge

## CreatePropertyCharge

Creates a PropertyCharge. Provide the unified PropertyCharge fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyCharge.

### Example Usage

<!-- UsageSnippet language="go" operationID="createPropertyCharge" method="post" path="/property/{connection_id}/charge" example="property_charge" -->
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

    res, err := s.Charge.CreatePropertyCharge(ctx, operations.CreatePropertyChargeRequest{
        PropertyCharge: shared.PropertyCharge{
            BalanceAmount: unifiedgosdk.Pointer[float64](2174.0),
            CreatedAt: types.MustNewTimeFromString("2020-02-13T15:06:35.052Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            DueAt: types.MustNewTimeFromString("2023-06-13T08:54:02.758Z"),
            ID: unifiedgosdk.Pointer("3e09b4b1-f95e-4fbb-86d7-0d5fb7a0c024"),
            IsRecurring: unifiedgosdk.Pointer(true),
            Metadata: []shared.PropertyMetadata{},
            Name: unifiedgosdk.Pointer("Rent"),
            PostedAt: types.MustNewTimeFromString("2023-06-13T08:54:02.758Z"),
            TotalAmount: unifiedgosdk.Pointer[float64](2174.0),
            Type: shared.PropertyChargeTypeRent.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2021-08-09T08:35:53.302Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyCharge != nil {
        switch res.PropertyCharge.Mapped.Type {
            case shared.PropertyChargeMappedTypeMapOfAny:
                // res.PropertyCharge.Mapped.MapOfAny is populated
            case shared.PropertyChargeMappedTypeStr:
                // res.PropertyCharge.Mapped.Str is populated
            case shared.PropertyChargeMappedTypeNumber:
                // res.PropertyCharge.Mapped.Number is populated
            case shared.PropertyChargeMappedTypeBoolean:
                // res.PropertyCharge.Mapped.Boolean is populated
            case shared.PropertyChargeMappedTypeArrayOfPropertyCharge5:
                // res.PropertyCharge.Mapped.ArrayOfPropertyCharge5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.CreatePropertyChargeRequest](../../pkg/models/operations/createpropertychargerequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.CreatePropertyChargeResponse](../../pkg/models/operations/createpropertychargeresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetPropertyCharge

Retrieves a single PropertyCharge by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getPropertyCharge" method="get" path="/property/{connection_id}/charge/{id}" -->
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

    res, err := s.Charge.GetPropertyCharge(ctx, operations.GetPropertyChargeRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyCharge != nil {
        switch res.PropertyCharge.Mapped.Type {
            case shared.PropertyChargeMappedTypeMapOfAny:
                // res.PropertyCharge.Mapped.MapOfAny is populated
            case shared.PropertyChargeMappedTypeStr:
                // res.PropertyCharge.Mapped.Str is populated
            case shared.PropertyChargeMappedTypeNumber:
                // res.PropertyCharge.Mapped.Number is populated
            case shared.PropertyChargeMappedTypeBoolean:
                // res.PropertyCharge.Mapped.Boolean is populated
            case shared.PropertyChargeMappedTypeArrayOfPropertyCharge5:
                // res.PropertyCharge.Mapped.ArrayOfPropertyCharge5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.GetPropertyChargeRequest](../../pkg/models/operations/getpropertychargerequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.GetPropertyChargeResponse](../../pkg/models/operations/getpropertychargeresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListPropertyCharges

Returns a list of PropertyCharges. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listPropertyCharges" method="get" path="/property/{connection_id}/charge" -->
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

    res, err := s.Charge.ListPropertyCharges(ctx, operations.ListPropertyChargesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyCharges != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.ListPropertyChargesRequest](../../pkg/models/operations/listpropertychargesrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.ListPropertyChargesResponse](../../pkg/models/operations/listpropertychargesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchPropertyCharge

Updates the PropertyCharge identified by `id`. Provide the unified PropertyCharge fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchPropertyCharge" method="patch" path="/property/{connection_id}/charge/{id}" example="property_charge" -->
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

    res, err := s.Charge.PatchPropertyCharge(ctx, operations.PatchPropertyChargeRequest{
        PropertyCharge: shared.PropertyCharge{
            BalanceAmount: unifiedgosdk.Pointer[float64](2174.0),
            CreatedAt: types.MustNewTimeFromString("2020-02-13T15:06:35.052Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            DueAt: types.MustNewTimeFromString("2023-06-13T08:54:02.758Z"),
            ID: unifiedgosdk.Pointer("c8f5e14f-77e9-40ed-ae26-6c8e78295603"),
            IsRecurring: unifiedgosdk.Pointer(true),
            Metadata: []shared.PropertyMetadata{},
            Name: unifiedgosdk.Pointer("Rent"),
            PostedAt: types.MustNewTimeFromString("2023-06-13T08:54:02.758Z"),
            TotalAmount: unifiedgosdk.Pointer[float64](2174.0),
            Type: shared.PropertyChargeTypeRent.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2021-08-09T08:35:53.304Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyCharge != nil {
        switch res.PropertyCharge.Mapped.Type {
            case shared.PropertyChargeMappedTypeMapOfAny:
                // res.PropertyCharge.Mapped.MapOfAny is populated
            case shared.PropertyChargeMappedTypeStr:
                // res.PropertyCharge.Mapped.Str is populated
            case shared.PropertyChargeMappedTypeNumber:
                // res.PropertyCharge.Mapped.Number is populated
            case shared.PropertyChargeMappedTypeBoolean:
                // res.PropertyCharge.Mapped.Boolean is populated
            case shared.PropertyChargeMappedTypeArrayOfPropertyCharge5:
                // res.PropertyCharge.Mapped.ArrayOfPropertyCharge5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.PatchPropertyChargeRequest](../../pkg/models/operations/patchpropertychargerequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.PatchPropertyChargeResponse](../../pkg/models/operations/patchpropertychargeresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemovePropertyCharge

Deletes the PropertyCharge identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removePropertyCharge" method="delete" path="/property/{connection_id}/charge/{id}" -->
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

    res, err := s.Charge.RemovePropertyCharge(ctx, operations.RemovePropertyChargeRequest{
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

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.RemovePropertyChargeRequest](../../pkg/models/operations/removepropertychargerequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.RemovePropertyChargeResponse](../../pkg/models/operations/removepropertychargeresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdatePropertyCharge

Updates the PropertyCharge identified by `id`. Provide the unified PropertyCharge fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updatePropertyCharge" method="put" path="/property/{connection_id}/charge/{id}" example="property_charge" -->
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

    res, err := s.Charge.UpdatePropertyCharge(ctx, operations.UpdatePropertyChargeRequest{
        PropertyCharge: shared.PropertyCharge{
            BalanceAmount: unifiedgosdk.Pointer[float64](2174.0),
            CreatedAt: types.MustNewTimeFromString("2020-02-13T15:06:35.052Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            DueAt: types.MustNewTimeFromString("2023-06-13T08:54:02.758Z"),
            ID: unifiedgosdk.Pointer("c8f5e14f-77e9-40ed-ae26-6c8e78295603"),
            IsRecurring: unifiedgosdk.Pointer(true),
            Metadata: []shared.PropertyMetadata{},
            Name: unifiedgosdk.Pointer("Rent"),
            PostedAt: types.MustNewTimeFromString("2023-06-13T08:54:02.758Z"),
            TotalAmount: unifiedgosdk.Pointer[float64](2174.0),
            Type: shared.PropertyChargeTypeRent.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2021-08-09T08:35:53.304Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyCharge != nil {
        switch res.PropertyCharge.Mapped.Type {
            case shared.PropertyChargeMappedTypeMapOfAny:
                // res.PropertyCharge.Mapped.MapOfAny is populated
            case shared.PropertyChargeMappedTypeStr:
                // res.PropertyCharge.Mapped.Str is populated
            case shared.PropertyChargeMappedTypeNumber:
                // res.PropertyCharge.Mapped.Number is populated
            case shared.PropertyChargeMappedTypeBoolean:
                // res.PropertyCharge.Mapped.Boolean is populated
            case shared.PropertyChargeMappedTypeArrayOfPropertyCharge5:
                // res.PropertyCharge.Mapped.ArrayOfPropertyCharge5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.UpdatePropertyChargeRequest](../../pkg/models/operations/updatepropertychargerequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.UpdatePropertyChargeResponse](../../pkg/models/operations/updatepropertychargeresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |