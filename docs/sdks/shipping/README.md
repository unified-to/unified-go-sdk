# Shipping

## Overview

### Available Operations

* [CreateShippingLabel](#createshippinglabel) - Create a label
* [CreateShippingRate](#createshippingrate) - Create a rate
* [CreateShippingShipment](#createshippingshipment) - Create a shipment
* [GetShippingCarrier](#getshippingcarrier) - Retrieve a carrier
* [GetShippingLabel](#getshippinglabel) - Retrieve a label
* [GetShippingShipment](#getshippingshipment) - Retrieve a shipment
* [GetShippingTracking](#getshippingtracking) - Retrieve a tracking
* [ListShippingCarriers](#listshippingcarriers) - List all carriers
* [ListShippingLabels](#listshippinglabels) - List all labels
* [ListShippingShipments](#listshippingshipments) - List all shipments
* [ListShippingTrackings](#listshippingtrackings) - List all trackings
* [PatchShippingLabel](#patchshippinglabel) - Update a label
* [PatchShippingShipment](#patchshippingshipment) - Update a shipment
* [RemoveShippingLabel](#removeshippinglabel) - Remove a label
* [RemoveShippingShipment](#removeshippingshipment) - Remove a shipment
* [UpdateShippingLabel](#updateshippinglabel) - Update a label
* [UpdateShippingShipment](#updateshippingshipment) - Update a shipment

## CreateShippingLabel

Creates a ShippingLabel. Provide the unified ShippingLabel fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created ShippingLabel.

### Example Usage

<!-- UsageSnippet language="go" operationID="createShippingLabel" method="post" path="/shipping/{connection_id}/label" example="shipping_label" -->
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

    res, err := s.Shipping.CreateShippingLabel(ctx, operations.CreateShippingLabelRequest{
        ShippingLabel: shared.ShippingLabel{
            CreatedAt: types.MustNewTimeFromString("2022-11-18T16:45:38.067Z"),
            ID: unifiedgosdk.Pointer("2be05cb2-acb0-4eaa-9fd5-3ed6806e9f8d"),
            IsVoided: unifiedgosdk.Pointer(false),
            LabelCost: unifiedgosdk.Pointer[float64](40.83653403213248),
            LabelCostCurrency: unifiedgosdk.Pointer("USD"),
            LabelFormat: shared.LabelFormatPng.ToPointer(),
            LabelURL: unifiedgosdk.Pointer("https://labels.example.com/2be05cb2-acb0-4eaa-9fd5-3ed6806e9f8d.pdf"),
            Metadata: []shared.ShippingMetadata{},
            ServiceCode: unifiedgosdk.Pointer("GIz"),
            Status: shared.ShippingLabelStatusException.ToPointer(),
            TrackingNumber: unifiedgosdk.Pointer("0FOIBUJ6DZYJ"),
            UpdatedAt: types.MustNewTimeFromString("2024-05-22T19:25:28.856Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ShippingLabel != nil {
        switch res.ShippingLabel.Mapped.Type {
            case shared.ShippingLabelMappedTypeMapOfAny:
                // res.ShippingLabel.Mapped.MapOfAny is populated
            case shared.ShippingLabelMappedTypeStr:
                // res.ShippingLabel.Mapped.Str is populated
            case shared.ShippingLabelMappedTypeNumber:
                // res.ShippingLabel.Mapped.Number is populated
            case shared.ShippingLabelMappedTypeBoolean:
                // res.ShippingLabel.Mapped.Boolean is populated
            case shared.ShippingLabelMappedTypeArrayOfShippingLabel5:
                // res.ShippingLabel.Mapped.ArrayOfShippingLabel5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.CreateShippingLabelRequest](../../pkg/models/operations/createshippinglabelrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.CreateShippingLabelResponse](../../pkg/models/operations/createshippinglabelresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreateShippingRate

Creates a ShippingRate. Provide the unified ShippingRate fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created ShippingRate.

### Example Usage

<!-- UsageSnippet language="go" operationID="createShippingRate" method="post" path="/shipping/{connection_id}/rate" example="shipping_rate" -->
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

    res, err := s.Shipping.CreateShippingRate(ctx, operations.CreateShippingRateRequest{
        ShippingRate: shared.ShippingRate{
            Currency: unifiedgosdk.Pointer("USD"),
            ID: unifiedgosdk.Pointer("a759f15b-1bd2-4478-b035-bad00be1df3b"),
            Metadata: []shared.ShippingMetadata{},
            Rates: []shared.ShippingRateRate{
                shared.ShippingRateRate{
                    Amount: unifiedgosdk.Pointer[float64](44.72),
                    BaseAmount: unifiedgosdk.Pointer[float64](46.01),
                    Currency: unifiedgosdk.Pointer("USD"),
                    DeliveryDays: unifiedgosdk.Pointer[float64](2.0),
                    Description: unifiedgosdk.Pointer("Bos turpis pax amet dolorem sufficio demonstro complectus benevolentia rerum."),
                    DiscountAmount: unifiedgosdk.Pointer[float64](4.6),
                    EstimatedDays: unifiedgosdk.Pointer[float64](2.0),
                    EstimatedDeliveryEndAt: types.MustNewTimeFromString("2021-09-03T01:03:36.021Z"),
                    IsNegotiatedRate: unifiedgosdk.Pointer(true),
                    TaxAmount: unifiedgosdk.Pointer[float64](3.31),
                    Title: "Express",
                },
            },
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ShippingRate != nil {
        switch res.ShippingRate.Mapped.Type {
            case shared.ShippingRateMappedTypeMapOfAny:
                // res.ShippingRate.Mapped.MapOfAny is populated
            case shared.ShippingRateMappedTypeStr:
                // res.ShippingRate.Mapped.Str is populated
            case shared.ShippingRateMappedTypeNumber:
                // res.ShippingRate.Mapped.Number is populated
            case shared.ShippingRateMappedTypeBoolean:
                // res.ShippingRate.Mapped.Boolean is populated
            case shared.ShippingRateMappedTypeArrayOfShippingRate5:
                // res.ShippingRate.Mapped.ArrayOfShippingRate5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.CreateShippingRateRequest](../../pkg/models/operations/createshippingraterequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.CreateShippingRateResponse](../../pkg/models/operations/createshippingrateresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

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

    res, err := s.Shipping.CreateShippingShipment(ctx, operations.CreateShippingShipmentRequest{
        ShippingShipment: shared.ShippingShipment{
            CreatedAt: types.MustNewTimeFromString("2022-09-12T03:11:28.960Z"),
            ID: unifiedgosdk.Pointer("b8be52db-5654-43cb-a564-57e2503d6acf"),
            IsReturn: unifiedgosdk.Pointer(false),
            Lineitems: []shared.ShippingShipmentLineitem{},
            Metadata: []shared.ShippingMetadata{},
            RateCurrency: unifiedgosdk.Pointer("USD"),
            RateEstimatedDays: unifiedgosdk.Pointer[float64](4.0),
            RateServiceName: unifiedgosdk.Pointer("2nd Day Air"),
            ServiceCode: unifiedgosdk.Pointer("OVERNIGHT"),
            ShippedAt: types.MustNewTimeFromString("2022-09-12T07:26:48.479Z"),
            Status: shared.ShippingShipmentStatusDelivered.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2022-11-18T01:24:47.624Z"),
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

## GetShippingCarrier

Retrieves a single ShippingCarrier by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getShippingCarrier" method="get" path="/shipping/{connection_id}/carrier/{id}" -->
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

    res, err := s.Shipping.GetShippingCarrier(ctx, operations.GetShippingCarrierRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ShippingCarrier != nil {
        switch res.ShippingCarrier.Mapped.Type {
            case shared.ShippingCarrierMappedTypeMapOfAny:
                // res.ShippingCarrier.Mapped.MapOfAny is populated
            case shared.ShippingCarrierMappedTypeStr:
                // res.ShippingCarrier.Mapped.Str is populated
            case shared.ShippingCarrierMappedTypeNumber:
                // res.ShippingCarrier.Mapped.Number is populated
            case shared.ShippingCarrierMappedTypeBoolean:
                // res.ShippingCarrier.Mapped.Boolean is populated
            case shared.ShippingCarrierMappedTypeArrayOfShippingCarrier5:
                // res.ShippingCarrier.Mapped.ArrayOfShippingCarrier5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.GetShippingCarrierRequest](../../pkg/models/operations/getshippingcarrierrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.GetShippingCarrierResponse](../../pkg/models/operations/getshippingcarrierresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetShippingLabel

Retrieves a single ShippingLabel by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getShippingLabel" method="get" path="/shipping/{connection_id}/label/{id}" -->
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

    res, err := s.Shipping.GetShippingLabel(ctx, operations.GetShippingLabelRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ShippingLabel != nil {
        switch res.ShippingLabel.Mapped.Type {
            case shared.ShippingLabelMappedTypeMapOfAny:
                // res.ShippingLabel.Mapped.MapOfAny is populated
            case shared.ShippingLabelMappedTypeStr:
                // res.ShippingLabel.Mapped.Str is populated
            case shared.ShippingLabelMappedTypeNumber:
                // res.ShippingLabel.Mapped.Number is populated
            case shared.ShippingLabelMappedTypeBoolean:
                // res.ShippingLabel.Mapped.Boolean is populated
            case shared.ShippingLabelMappedTypeArrayOfShippingLabel5:
                // res.ShippingLabel.Mapped.ArrayOfShippingLabel5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.GetShippingLabelRequest](../../pkg/models/operations/getshippinglabelrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.GetShippingLabelResponse](../../pkg/models/operations/getshippinglabelresponse.md), error**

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

    res, err := s.Shipping.GetShippingShipment(ctx, operations.GetShippingShipmentRequest{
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

## GetShippingTracking

Retrieves a single ShippingTracking by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getShippingTracking" method="get" path="/shipping/{connection_id}/tracking/{id}" -->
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

    res, err := s.Shipping.GetShippingTracking(ctx, operations.GetShippingTrackingRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ShippingTracking != nil {
        switch res.ShippingTracking.Mapped.Type {
            case shared.ShippingTrackingMappedTypeMapOfAny:
                // res.ShippingTracking.Mapped.MapOfAny is populated
            case shared.ShippingTrackingMappedTypeStr:
                // res.ShippingTracking.Mapped.Str is populated
            case shared.ShippingTrackingMappedTypeNumber:
                // res.ShippingTracking.Mapped.Number is populated
            case shared.ShippingTrackingMappedTypeBoolean:
                // res.ShippingTracking.Mapped.Boolean is populated
            case shared.ShippingTrackingMappedTypeArrayOfShippingTracking5:
                // res.ShippingTracking.Mapped.ArrayOfShippingTracking5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.GetShippingTrackingRequest](../../pkg/models/operations/getshippingtrackingrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.GetShippingTrackingResponse](../../pkg/models/operations/getshippingtrackingresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListShippingCarriers

Returns a list of ShippingCarriers. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listShippingCarriers" method="get" path="/shipping/{connection_id}/carrier" -->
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

    res, err := s.Shipping.ListShippingCarriers(ctx, operations.ListShippingCarriersRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ShippingCarriers != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.ListShippingCarriersRequest](../../pkg/models/operations/listshippingcarriersrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.ListShippingCarriersResponse](../../pkg/models/operations/listshippingcarriersresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListShippingLabels

Returns a list of ShippingLabels. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listShippingLabels" method="get" path="/shipping/{connection_id}/label" -->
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

    res, err := s.Shipping.ListShippingLabels(ctx, operations.ListShippingLabelsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ShippingLabels != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.ListShippingLabelsRequest](../../pkg/models/operations/listshippinglabelsrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.ListShippingLabelsResponse](../../pkg/models/operations/listshippinglabelsresponse.md), error**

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

    res, err := s.Shipping.ListShippingShipments(ctx, operations.ListShippingShipmentsRequest{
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

## ListShippingTrackings

Returns a list of ShippingTrackings. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listShippingTrackings" method="get" path="/shipping/{connection_id}/tracking" -->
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

    res, err := s.Shipping.ListShippingTrackings(ctx, operations.ListShippingTrackingsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ShippingTrackings != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.ListShippingTrackingsRequest](../../pkg/models/operations/listshippingtrackingsrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.ListShippingTrackingsResponse](../../pkg/models/operations/listshippingtrackingsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchShippingLabel

Updates the ShippingLabel identified by `id`. Provide the unified ShippingLabel fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchShippingLabel" method="patch" path="/shipping/{connection_id}/label/{id}" example="shipping_label" -->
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

    res, err := s.Shipping.PatchShippingLabel(ctx, operations.PatchShippingLabelRequest{
        ShippingLabel: shared.ShippingLabel{
            CreatedAt: types.MustNewTimeFromString("2022-11-18T16:45:38.067Z"),
            ID: unifiedgosdk.Pointer("996e3911-b879-44f3-8942-4157c6f8b2a2"),
            IsVoided: unifiedgosdk.Pointer(false),
            LabelCost: unifiedgosdk.Pointer[float64](40.83653403213248),
            LabelCostCurrency: unifiedgosdk.Pointer("USD"),
            LabelFormat: shared.LabelFormatPng.ToPointer(),
            LabelURL: unifiedgosdk.Pointer("https://labels.example.com/996e3911-b879-44f3-8942-4157c6f8b2a2.pdf"),
            Metadata: []shared.ShippingMetadata{},
            ServiceCode: unifiedgosdk.Pointer("GIz"),
            Status: shared.ShippingLabelStatusException.ToPointer(),
            TrackingNumber: unifiedgosdk.Pointer("0FOIBUJ6DZYJ"),
            UpdatedAt: types.MustNewTimeFromString("2024-05-22T19:25:28.859Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ShippingLabel != nil {
        switch res.ShippingLabel.Mapped.Type {
            case shared.ShippingLabelMappedTypeMapOfAny:
                // res.ShippingLabel.Mapped.MapOfAny is populated
            case shared.ShippingLabelMappedTypeStr:
                // res.ShippingLabel.Mapped.Str is populated
            case shared.ShippingLabelMappedTypeNumber:
                // res.ShippingLabel.Mapped.Number is populated
            case shared.ShippingLabelMappedTypeBoolean:
                // res.ShippingLabel.Mapped.Boolean is populated
            case shared.ShippingLabelMappedTypeArrayOfShippingLabel5:
                // res.ShippingLabel.Mapped.ArrayOfShippingLabel5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.PatchShippingLabelRequest](../../pkg/models/operations/patchshippinglabelrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.PatchShippingLabelResponse](../../pkg/models/operations/patchshippinglabelresponse.md), error**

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

    res, err := s.Shipping.PatchShippingShipment(ctx, operations.PatchShippingShipmentRequest{
        ShippingShipment: shared.ShippingShipment{
            CreatedAt: types.MustNewTimeFromString("2022-09-12T03:11:28.960Z"),
            ID: unifiedgosdk.Pointer("76504134-89f9-4a82-a5d6-ae248ae79cb2"),
            IsReturn: unifiedgosdk.Pointer(false),
            Lineitems: []shared.ShippingShipmentLineitem{},
            Metadata: []shared.ShippingMetadata{},
            RateCurrency: unifiedgosdk.Pointer("USD"),
            RateEstimatedDays: unifiedgosdk.Pointer[float64](4.0),
            RateServiceName: unifiedgosdk.Pointer("2nd Day Air"),
            ServiceCode: unifiedgosdk.Pointer("OVERNIGHT"),
            ShippedAt: types.MustNewTimeFromString("2022-09-12T07:26:48.479Z"),
            Status: shared.ShippingShipmentStatusDelivered.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2022-11-18T01:24:47.625Z"),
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

## RemoveShippingLabel

Deletes the ShippingLabel identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeShippingLabel" method="delete" path="/shipping/{connection_id}/label/{id}" -->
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

    res, err := s.Shipping.RemoveShippingLabel(ctx, operations.RemoveShippingLabelRequest{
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
| `request`                                                                                          | [operations.RemoveShippingLabelRequest](../../pkg/models/operations/removeshippinglabelrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.RemoveShippingLabelResponse](../../pkg/models/operations/removeshippinglabelresponse.md), error**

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

    res, err := s.Shipping.RemoveShippingShipment(ctx, operations.RemoveShippingShipmentRequest{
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

## UpdateShippingLabel

Updates the ShippingLabel identified by `id`. Provide the unified ShippingLabel fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateShippingLabel" method="put" path="/shipping/{connection_id}/label/{id}" example="shipping_label" -->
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

    res, err := s.Shipping.UpdateShippingLabel(ctx, operations.UpdateShippingLabelRequest{
        ShippingLabel: shared.ShippingLabel{
            CreatedAt: types.MustNewTimeFromString("2022-11-18T16:45:38.067Z"),
            ID: unifiedgosdk.Pointer("996e3911-b879-44f3-8942-4157c6f8b2a2"),
            IsVoided: unifiedgosdk.Pointer(false),
            LabelCost: unifiedgosdk.Pointer[float64](40.83653403213248),
            LabelCostCurrency: unifiedgosdk.Pointer("USD"),
            LabelFormat: shared.LabelFormatPng.ToPointer(),
            LabelURL: unifiedgosdk.Pointer("https://labels.example.com/996e3911-b879-44f3-8942-4157c6f8b2a2.pdf"),
            Metadata: []shared.ShippingMetadata{},
            ServiceCode: unifiedgosdk.Pointer("GIz"),
            Status: shared.ShippingLabelStatusException.ToPointer(),
            TrackingNumber: unifiedgosdk.Pointer("0FOIBUJ6DZYJ"),
            UpdatedAt: types.MustNewTimeFromString("2024-05-22T19:25:28.859Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ShippingLabel != nil {
        switch res.ShippingLabel.Mapped.Type {
            case shared.ShippingLabelMappedTypeMapOfAny:
                // res.ShippingLabel.Mapped.MapOfAny is populated
            case shared.ShippingLabelMappedTypeStr:
                // res.ShippingLabel.Mapped.Str is populated
            case shared.ShippingLabelMappedTypeNumber:
                // res.ShippingLabel.Mapped.Number is populated
            case shared.ShippingLabelMappedTypeBoolean:
                // res.ShippingLabel.Mapped.Boolean is populated
            case shared.ShippingLabelMappedTypeArrayOfShippingLabel5:
                // res.ShippingLabel.Mapped.ArrayOfShippingLabel5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.UpdateShippingLabelRequest](../../pkg/models/operations/updateshippinglabelrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.UpdateShippingLabelResponse](../../pkg/models/operations/updateshippinglabelresponse.md), error**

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

    res, err := s.Shipping.UpdateShippingShipment(ctx, operations.UpdateShippingShipmentRequest{
        ShippingShipment: shared.ShippingShipment{
            CreatedAt: types.MustNewTimeFromString("2022-09-12T03:11:28.960Z"),
            ID: unifiedgosdk.Pointer("76504134-89f9-4a82-a5d6-ae248ae79cb2"),
            IsReturn: unifiedgosdk.Pointer(false),
            Lineitems: []shared.ShippingShipmentLineitem{},
            Metadata: []shared.ShippingMetadata{},
            RateCurrency: unifiedgosdk.Pointer("USD"),
            RateEstimatedDays: unifiedgosdk.Pointer[float64](4.0),
            RateServiceName: unifiedgosdk.Pointer("2nd Day Air"),
            ServiceCode: unifiedgosdk.Pointer("OVERNIGHT"),
            ShippedAt: types.MustNewTimeFromString("2022-09-12T07:26:48.479Z"),
            Status: shared.ShippingShipmentStatusDelivered.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2022-11-18T01:24:47.625Z"),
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