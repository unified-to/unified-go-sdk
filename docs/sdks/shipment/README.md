# Shipment

## Overview

### Available Operations

* [CreateShippingShipment](#createshippingshipment) - Create a shipment
* [GetShippingShipment](#getshippingshipment) - Retrieve a shipment
* [ListShippingShipments](#listshippingshipments) - List all shipments
* [PatchShippingShipment](#patchshippingshipment) - Update a shipment
* [RemoveShippingShipment](#removeshippingshipment) - Remove a shipment
* [UpdateShippingShipment](#updateshippingshipment) - Update a shipment

## CreateShippingShipment

Creates a ShippingShipment. Provide the unified ShippingShipment fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created ShippingShipment.

### Example Usage

<!-- UsageSnippet language="go" operationID="createShippingShipment" method="post" path="/shipping/{connection_id}/shipment" example="shipping_shipment" -->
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

    res, err := s.Shipment.CreateShippingShipment(ctx, operations.CreateShippingShipmentRequest{
        ShippingShipment: shared.ShippingShipment{
            CreatedAt: types.MustNewTimeFromString("2022-09-12T03:11:28.960Z"),
            ID: unifiedgosdk.Pointer("d12e1532-373e-476f-99e6-5c46d8875e96"),
            IsReturn: unifiedgosdk.Pointer(false),
            Lineitems: []shared.ShippingShipmentLineitem{},
            Metadata: []shared.ShippingMetadata{},
            RateCurrency: unifiedgosdk.Pointer("USD"),
            RateEstimatedDays: unifiedgosdk.Pointer[float64](4.0),
            RateServiceName: unifiedgosdk.Pointer("2nd Day Air"),
            ServiceCode: unifiedgosdk.Pointer("OVERNIGHT"),
            ShippedAt: types.MustNewTimeFromString("2022-09-12T07:26:48.479Z"),
            Status: shared.ShippingShipmentStatusDelivered.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2022-11-18T02:23:51.209Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ShippingShipment != nil {
        switch res.ShippingShipment.Mapped.Type {
            case shared.ShippingShipmentMappedTypeMapOfAny:
                // res.ShippingShipment.Mapped.MapOfAny is populated
            case shared.ShippingShipmentMappedTypeStr:
                // res.ShippingShipment.Mapped.Str is populated
            case shared.ShippingShipmentMappedTypeNumber:
                // res.ShippingShipment.Mapped.Number is populated
            case shared.ShippingShipmentMappedTypeBoolean:
                // res.ShippingShipment.Mapped.Boolean is populated
            case shared.ShippingShipmentMappedTypeArrayOfShippingShipment5:
                // res.ShippingShipment.Mapped.ArrayOfShippingShipment5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.CreateShippingShipmentRequest](../../pkg/models/operations/createshippingshipmentrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.CreateShippingShipmentResponse](../../pkg/models/operations/createshippingshipmentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetShippingShipment

Retrieves a single ShippingShipment by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getShippingShipment" method="get" path="/shipping/{connection_id}/shipment/{id}" -->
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

    res, err := s.Shipment.GetShippingShipment(ctx, operations.GetShippingShipmentRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ShippingShipment != nil {
        switch res.ShippingShipment.Mapped.Type {
            case shared.ShippingShipmentMappedTypeMapOfAny:
                // res.ShippingShipment.Mapped.MapOfAny is populated
            case shared.ShippingShipmentMappedTypeStr:
                // res.ShippingShipment.Mapped.Str is populated
            case shared.ShippingShipmentMappedTypeNumber:
                // res.ShippingShipment.Mapped.Number is populated
            case shared.ShippingShipmentMappedTypeBoolean:
                // res.ShippingShipment.Mapped.Boolean is populated
            case shared.ShippingShipmentMappedTypeArrayOfShippingShipment5:
                // res.ShippingShipment.Mapped.ArrayOfShippingShipment5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.GetShippingShipmentRequest](../../pkg/models/operations/getshippingshipmentrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.GetShippingShipmentResponse](../../pkg/models/operations/getshippingshipmentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListShippingShipments

Returns a list of ShippingShipments. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listShippingShipments" method="get" path="/shipping/{connection_id}/shipment" -->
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

    res, err := s.Shipment.ListShippingShipments(ctx, operations.ListShippingShipmentsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ShippingShipments != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.ListShippingShipmentsRequest](../../pkg/models/operations/listshippingshipmentsrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.ListShippingShipmentsResponse](../../pkg/models/operations/listshippingshipmentsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchShippingShipment

Updates the ShippingShipment identified by `id`. Provide the unified ShippingShipment fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchShippingShipment" method="patch" path="/shipping/{connection_id}/shipment/{id}" example="shipping_shipment" -->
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

    res, err := s.Shipment.PatchShippingShipment(ctx, operations.PatchShippingShipmentRequest{
        ShippingShipment: shared.ShippingShipment{
            CreatedAt: types.MustNewTimeFromString("2022-09-12T03:11:28.960Z"),
            ID: unifiedgosdk.Pointer("91fd6aeb-4206-43f4-8a40-8c264842e745"),
            IsReturn: unifiedgosdk.Pointer(false),
            Lineitems: []shared.ShippingShipmentLineitem{},
            Metadata: []shared.ShippingMetadata{},
            RateCurrency: unifiedgosdk.Pointer("USD"),
            RateEstimatedDays: unifiedgosdk.Pointer[float64](4.0),
            RateServiceName: unifiedgosdk.Pointer("2nd Day Air"),
            ServiceCode: unifiedgosdk.Pointer("OVERNIGHT"),
            ShippedAt: types.MustNewTimeFromString("2022-09-12T07:26:48.479Z"),
            Status: shared.ShippingShipmentStatusDelivered.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2022-11-18T02:23:51.210Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ShippingShipment != nil {
        switch res.ShippingShipment.Mapped.Type {
            case shared.ShippingShipmentMappedTypeMapOfAny:
                // res.ShippingShipment.Mapped.MapOfAny is populated
            case shared.ShippingShipmentMappedTypeStr:
                // res.ShippingShipment.Mapped.Str is populated
            case shared.ShippingShipmentMappedTypeNumber:
                // res.ShippingShipment.Mapped.Number is populated
            case shared.ShippingShipmentMappedTypeBoolean:
                // res.ShippingShipment.Mapped.Boolean is populated
            case shared.ShippingShipmentMappedTypeArrayOfShippingShipment5:
                // res.ShippingShipment.Mapped.ArrayOfShippingShipment5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.PatchShippingShipmentRequest](../../pkg/models/operations/patchshippingshipmentrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.PatchShippingShipmentResponse](../../pkg/models/operations/patchshippingshipmentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveShippingShipment

Deletes the ShippingShipment identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeShippingShipment" method="delete" path="/shipping/{connection_id}/shipment/{id}" -->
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

    res, err := s.Shipment.RemoveShippingShipment(ctx, operations.RemoveShippingShipmentRequest{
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
| `request`                                                                                                | [operations.RemoveShippingShipmentRequest](../../pkg/models/operations/removeshippingshipmentrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.RemoveShippingShipmentResponse](../../pkg/models/operations/removeshippingshipmentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateShippingShipment

Updates the ShippingShipment identified by `id`. Provide the unified ShippingShipment fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateShippingShipment" method="put" path="/shipping/{connection_id}/shipment/{id}" example="shipping_shipment" -->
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

    res, err := s.Shipment.UpdateShippingShipment(ctx, operations.UpdateShippingShipmentRequest{
        ShippingShipment: shared.ShippingShipment{
            CreatedAt: types.MustNewTimeFromString("2022-09-12T03:11:28.960Z"),
            ID: unifiedgosdk.Pointer("91fd6aeb-4206-43f4-8a40-8c264842e745"),
            IsReturn: unifiedgosdk.Pointer(false),
            Lineitems: []shared.ShippingShipmentLineitem{},
            Metadata: []shared.ShippingMetadata{},
            RateCurrency: unifiedgosdk.Pointer("USD"),
            RateEstimatedDays: unifiedgosdk.Pointer[float64](4.0),
            RateServiceName: unifiedgosdk.Pointer("2nd Day Air"),
            ServiceCode: unifiedgosdk.Pointer("OVERNIGHT"),
            ShippedAt: types.MustNewTimeFromString("2022-09-12T07:26:48.479Z"),
            Status: shared.ShippingShipmentStatusDelivered.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2022-11-18T02:23:51.210Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ShippingShipment != nil {
        switch res.ShippingShipment.Mapped.Type {
            case shared.ShippingShipmentMappedTypeMapOfAny:
                // res.ShippingShipment.Mapped.MapOfAny is populated
            case shared.ShippingShipmentMappedTypeStr:
                // res.ShippingShipment.Mapped.Str is populated
            case shared.ShippingShipmentMappedTypeNumber:
                // res.ShippingShipment.Mapped.Number is populated
            case shared.ShippingShipmentMappedTypeBoolean:
                // res.ShippingShipment.Mapped.Boolean is populated
            case shared.ShippingShipmentMappedTypeArrayOfShippingShipment5:
                // res.ShippingShipment.Mapped.ArrayOfShippingShipment5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.UpdateShippingShipmentRequest](../../pkg/models/operations/updateshippingshipmentrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.UpdateShippingShipmentResponse](../../pkg/models/operations/updateshippingshipmentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |