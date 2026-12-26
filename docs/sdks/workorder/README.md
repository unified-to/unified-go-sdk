# Workorder

## Overview

### Available Operations

* [CreatePropertyWorkorder](#createpropertyworkorder) - Create a workorder
* [GetPropertyWorkorder](#getpropertyworkorder) - Retrieve a workorder
* [ListPropertyWorkorders](#listpropertyworkorders) - List all workorders
* [PatchPropertyWorkorder](#patchpropertyworkorder) - Update a workorder
* [RemovePropertyWorkorder](#removepropertyworkorder) - Remove a workorder
* [UpdatePropertyWorkorder](#updatepropertyworkorder) - Update a workorder

## CreatePropertyWorkorder

Creates a PropertyWorkorder. Provide the unified PropertyWorkorder fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyWorkorder.

### Example Usage

<!-- UsageSnippet language="go" operationID="createPropertyWorkorder" method="post" path="/property/{connection_id}/workorder" example="property_workorder" -->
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

    res, err := s.Workorder.CreatePropertyWorkorder(ctx, operations.CreatePropertyWorkorderRequest{
        PropertyWorkorder: shared.PropertyWorkorder{
            Category: unifiedgosdk.Pointer("General"),
            CompletedAt: types.MustNewTimeFromString("2021-12-17T02:01:33.368Z"),
            CostAmount: unifiedgosdk.Pointer[float64](1363.0),
            CreatedAt: types.MustNewTimeFromString("2020-02-29T13:01:14.602Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            Description: unifiedgosdk.Pointer("Substantia confido accommodo verumtamen valetudo numquam."),
            DueAt: types.MustNewTimeFromString("2024-01-05T21:50:39.334Z"),
            ID: unifiedgosdk.Pointer("7a6bf3a7-7577-4f74-897e-e6a01cd65736"),
            IsEntryPermitted: unifiedgosdk.Pointer(false),
            Metadata: []shared.PropertyMetadata{},
            Name: unifiedgosdk.Pointer("Broken dishwasher"),
            Priority: shared.PriorityHigh.ToPointer(),
            ScheduledAt: types.MustNewTimeFromString("2024-01-02T03:43:37.840Z"),
            Status: shared.PropertyWorkorderStatusCompleted.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2020-11-29T15:37:04.378Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyWorkorder != nil {
        switch res.PropertyWorkorder.Mapped.Type {
            case shared.PropertyWorkorderMappedTypeMapOfAny:
                // res.PropertyWorkorder.Mapped.MapOfAny is populated
            case shared.PropertyWorkorderMappedTypeStr:
                // res.PropertyWorkorder.Mapped.Str is populated
            case shared.PropertyWorkorderMappedTypeNumber:
                // res.PropertyWorkorder.Mapped.Number is populated
            case shared.PropertyWorkorderMappedTypeBoolean:
                // res.PropertyWorkorder.Mapped.Boolean is populated
            case shared.PropertyWorkorderMappedTypeArrayOfPropertyWorkorder5:
                // res.PropertyWorkorder.Mapped.ArrayOfPropertyWorkorder5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                      | :heavy_check_mark:                                                                                         | The context to use for the request.                                                                        |
| `request`                                                                                                  | [operations.CreatePropertyWorkorderRequest](../../pkg/models/operations/createpropertyworkorderrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.CreatePropertyWorkorderResponse](../../pkg/models/operations/createpropertyworkorderresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetPropertyWorkorder

Retrieves a single PropertyWorkorder by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getPropertyWorkorder" method="get" path="/property/{connection_id}/workorder/{id}" -->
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

    res, err := s.Workorder.GetPropertyWorkorder(ctx, operations.GetPropertyWorkorderRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyWorkorder != nil {
        switch res.PropertyWorkorder.Mapped.Type {
            case shared.PropertyWorkorderMappedTypeMapOfAny:
                // res.PropertyWorkorder.Mapped.MapOfAny is populated
            case shared.PropertyWorkorderMappedTypeStr:
                // res.PropertyWorkorder.Mapped.Str is populated
            case shared.PropertyWorkorderMappedTypeNumber:
                // res.PropertyWorkorder.Mapped.Number is populated
            case shared.PropertyWorkorderMappedTypeBoolean:
                // res.PropertyWorkorder.Mapped.Boolean is populated
            case shared.PropertyWorkorderMappedTypeArrayOfPropertyWorkorder5:
                // res.PropertyWorkorder.Mapped.ArrayOfPropertyWorkorder5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.GetPropertyWorkorderRequest](../../pkg/models/operations/getpropertyworkorderrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.GetPropertyWorkorderResponse](../../pkg/models/operations/getpropertyworkorderresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListPropertyWorkorders

Returns a list of PropertyWorkorders. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listPropertyWorkorders" method="get" path="/property/{connection_id}/workorder" -->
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

    res, err := s.Workorder.ListPropertyWorkorders(ctx, operations.ListPropertyWorkordersRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyWorkorders != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.ListPropertyWorkordersRequest](../../pkg/models/operations/listpropertyworkordersrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.ListPropertyWorkordersResponse](../../pkg/models/operations/listpropertyworkordersresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchPropertyWorkorder

Updates the PropertyWorkorder identified by `id`. Provide the unified PropertyWorkorder fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchPropertyWorkorder" method="patch" path="/property/{connection_id}/workorder/{id}" example="property_workorder" -->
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

    res, err := s.Workorder.PatchPropertyWorkorder(ctx, operations.PatchPropertyWorkorderRequest{
        PropertyWorkorder: shared.PropertyWorkorder{
            Category: unifiedgosdk.Pointer("General"),
            CompletedAt: types.MustNewTimeFromString("2021-12-17T02:01:33.369Z"),
            CostAmount: unifiedgosdk.Pointer[float64](1363.0),
            CreatedAt: types.MustNewTimeFromString("2020-02-29T13:01:14.602Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            Description: unifiedgosdk.Pointer("Substantia confido accommodo verumtamen valetudo numquam."),
            DueAt: types.MustNewTimeFromString("2024-01-05T21:50:39.334Z"),
            ID: unifiedgosdk.Pointer("10bdc378-b215-44b7-917d-dffc5abf82ad"),
            IsEntryPermitted: unifiedgosdk.Pointer(false),
            Metadata: []shared.PropertyMetadata{},
            Name: unifiedgosdk.Pointer("Broken dishwasher"),
            Priority: shared.PriorityHigh.ToPointer(),
            ScheduledAt: types.MustNewTimeFromString("2024-01-02T03:43:37.840Z"),
            Status: shared.PropertyWorkorderStatusCompleted.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2020-11-29T15:37:04.378Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyWorkorder != nil {
        switch res.PropertyWorkorder.Mapped.Type {
            case shared.PropertyWorkorderMappedTypeMapOfAny:
                // res.PropertyWorkorder.Mapped.MapOfAny is populated
            case shared.PropertyWorkorderMappedTypeStr:
                // res.PropertyWorkorder.Mapped.Str is populated
            case shared.PropertyWorkorderMappedTypeNumber:
                // res.PropertyWorkorder.Mapped.Number is populated
            case shared.PropertyWorkorderMappedTypeBoolean:
                // res.PropertyWorkorder.Mapped.Boolean is populated
            case shared.PropertyWorkorderMappedTypeArrayOfPropertyWorkorder5:
                // res.PropertyWorkorder.Mapped.ArrayOfPropertyWorkorder5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.PatchPropertyWorkorderRequest](../../pkg/models/operations/patchpropertyworkorderrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.PatchPropertyWorkorderResponse](../../pkg/models/operations/patchpropertyworkorderresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemovePropertyWorkorder

Deletes the PropertyWorkorder identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removePropertyWorkorder" method="delete" path="/property/{connection_id}/workorder/{id}" -->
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

    res, err := s.Workorder.RemovePropertyWorkorder(ctx, operations.RemovePropertyWorkorderRequest{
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

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                      | :heavy_check_mark:                                                                                         | The context to use for the request.                                                                        |
| `request`                                                                                                  | [operations.RemovePropertyWorkorderRequest](../../pkg/models/operations/removepropertyworkorderrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.RemovePropertyWorkorderResponse](../../pkg/models/operations/removepropertyworkorderresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdatePropertyWorkorder

Updates the PropertyWorkorder identified by `id`. Provide the unified PropertyWorkorder fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updatePropertyWorkorder" method="put" path="/property/{connection_id}/workorder/{id}" example="property_workorder" -->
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

    res, err := s.Workorder.UpdatePropertyWorkorder(ctx, operations.UpdatePropertyWorkorderRequest{
        PropertyWorkorder: shared.PropertyWorkorder{
            Category: unifiedgosdk.Pointer("General"),
            CompletedAt: types.MustNewTimeFromString("2021-12-17T02:01:33.369Z"),
            CostAmount: unifiedgosdk.Pointer[float64](1363.0),
            CreatedAt: types.MustNewTimeFromString("2020-02-29T13:01:14.602Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            Description: unifiedgosdk.Pointer("Substantia confido accommodo verumtamen valetudo numquam."),
            DueAt: types.MustNewTimeFromString("2024-01-05T21:50:39.334Z"),
            ID: unifiedgosdk.Pointer("10bdc378-b215-44b7-917d-dffc5abf82ad"),
            IsEntryPermitted: unifiedgosdk.Pointer(false),
            Metadata: []shared.PropertyMetadata{},
            Name: unifiedgosdk.Pointer("Broken dishwasher"),
            Priority: shared.PriorityHigh.ToPointer(),
            ScheduledAt: types.MustNewTimeFromString("2024-01-02T03:43:37.840Z"),
            Status: shared.PropertyWorkorderStatusCompleted.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2020-11-29T15:37:04.378Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyWorkorder != nil {
        switch res.PropertyWorkorder.Mapped.Type {
            case shared.PropertyWorkorderMappedTypeMapOfAny:
                // res.PropertyWorkorder.Mapped.MapOfAny is populated
            case shared.PropertyWorkorderMappedTypeStr:
                // res.PropertyWorkorder.Mapped.Str is populated
            case shared.PropertyWorkorderMappedTypeNumber:
                // res.PropertyWorkorder.Mapped.Number is populated
            case shared.PropertyWorkorderMappedTypeBoolean:
                // res.PropertyWorkorder.Mapped.Boolean is populated
            case shared.PropertyWorkorderMappedTypeArrayOfPropertyWorkorder5:
                // res.PropertyWorkorder.Mapped.ArrayOfPropertyWorkorder5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                      | :heavy_check_mark:                                                                                         | The context to use for the request.                                                                        |
| `request`                                                                                                  | [operations.UpdatePropertyWorkorderRequest](../../pkg/models/operations/updatepropertyworkorderrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.UpdatePropertyWorkorderResponse](../../pkg/models/operations/updatepropertyworkorderresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |