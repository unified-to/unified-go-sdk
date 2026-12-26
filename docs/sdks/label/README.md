# Label

## Overview

### Available Operations

* [CreateShippingLabel](#createshippinglabel) - Create a label
* [GetShippingLabel](#getshippinglabel) - Retrieve a label
* [ListShippingLabels](#listshippinglabels) - List all labels
* [PatchShippingLabel](#patchshippinglabel) - Update a label
* [RemoveShippingLabel](#removeshippinglabel) - Remove a label
* [UpdateShippingLabel](#updateshippinglabel) - Update a label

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

    res, err := s.Label.CreateShippingLabel(ctx, operations.CreateShippingLabelRequest{
        ShippingLabel: shared.ShippingLabel{
            CreatedAt: types.MustNewTimeFromString("2022-11-18T16:45:38.067Z"),
            ID: unifiedgosdk.Pointer("d6381ce1-e344-4090-b7b2-5283f4eeb1e3"),
            IsVoided: unifiedgosdk.Pointer(false),
            LabelCost: unifiedgosdk.Pointer[float64](40.83653403213248),
            LabelCostCurrency: unifiedgosdk.Pointer("USD"),
            LabelFormat: shared.LabelFormatPng.ToPointer(),
            LabelURL: unifiedgosdk.Pointer("https://labels.example.com/d6381ce1-e344-4090-b7b2-5283f4eeb1e3.pdf"),
            Metadata: []shared.ShippingMetadata{},
            ServiceCode: unifiedgosdk.Pointer("GIz"),
            Status: shared.ShippingLabelStatusException.ToPointer(),
            TrackingNumber: unifiedgosdk.Pointer("0FOIBUJ6DZYJ"),
            UpdatedAt: types.MustNewTimeFromString("2024-05-23T03:53:45.844Z"),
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

    res, err := s.Label.GetShippingLabel(ctx, operations.GetShippingLabelRequest{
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

    res, err := s.Label.ListShippingLabels(ctx, operations.ListShippingLabelsRequest{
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

    res, err := s.Label.PatchShippingLabel(ctx, operations.PatchShippingLabelRequest{
        ShippingLabel: shared.ShippingLabel{
            CreatedAt: types.MustNewTimeFromString("2022-11-18T16:45:38.067Z"),
            ID: unifiedgosdk.Pointer("5de354a4-adc3-4bd9-be97-8b28ac532acb"),
            IsVoided: unifiedgosdk.Pointer(false),
            LabelCost: unifiedgosdk.Pointer[float64](40.83653403213248),
            LabelCostCurrency: unifiedgosdk.Pointer("USD"),
            LabelFormat: shared.LabelFormatPng.ToPointer(),
            LabelURL: unifiedgosdk.Pointer("https://labels.example.com/5de354a4-adc3-4bd9-be97-8b28ac532acb.pdf"),
            Metadata: []shared.ShippingMetadata{},
            ServiceCode: unifiedgosdk.Pointer("GIz"),
            Status: shared.ShippingLabelStatusException.ToPointer(),
            TrackingNumber: unifiedgosdk.Pointer("0FOIBUJ6DZYJ"),
            UpdatedAt: types.MustNewTimeFromString("2024-05-23T03:53:45.846Z"),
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

    res, err := s.Label.RemoveShippingLabel(ctx, operations.RemoveShippingLabelRequest{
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

    res, err := s.Label.UpdateShippingLabel(ctx, operations.UpdateShippingLabelRequest{
        ShippingLabel: shared.ShippingLabel{
            CreatedAt: types.MustNewTimeFromString("2022-11-18T16:45:38.067Z"),
            ID: unifiedgosdk.Pointer("5de354a4-adc3-4bd9-be97-8b28ac532acb"),
            IsVoided: unifiedgosdk.Pointer(false),
            LabelCost: unifiedgosdk.Pointer[float64](40.83653403213248),
            LabelCostCurrency: unifiedgosdk.Pointer("USD"),
            LabelFormat: shared.LabelFormatPng.ToPointer(),
            LabelURL: unifiedgosdk.Pointer("https://labels.example.com/5de354a4-adc3-4bd9-be97-8b28ac532acb.pdf"),
            Metadata: []shared.ShippingMetadata{},
            ServiceCode: unifiedgosdk.Pointer("GIz"),
            Status: shared.ShippingLabelStatusException.ToPointer(),
            TrackingNumber: unifiedgosdk.Pointer("0FOIBUJ6DZYJ"),
            UpdatedAt: types.MustNewTimeFromString("2024-05-23T03:53:45.846Z"),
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