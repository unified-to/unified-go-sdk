# Bomline

## Overview

### Available Operations

* [CreatePlmBomline](#createplmbomline) - Create a bomline
* [GetPlmBomline](#getplmbomline) - Retrieve a bomline
* [ListPlmBomlines](#listplmbomlines) - List all bomlines
* [PatchPlmBomline](#patchplmbomline) - Update a bomline
* [RemovePlmBomline](#removeplmbomline) - Remove a bomline
* [UpdatePlmBomline](#updateplmbomline) - Update a bomline

## CreatePlmBomline

Creates a PlmBomline. Provide the unified PlmBomline fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PlmBomline.

### Example Usage

<!-- UsageSnippet language="go" operationID="createPlmBomline" method="post" path="/plm/{connection_id}/bomline" example="plm_bomline" -->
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

    res, err := s.Bomline.CreatePlmBomline(ctx, operations.CreatePlmBomlineRequest{
        PlmBomline: shared.PlmBomline{
            CreatedAt: types.MustNewTimeFromString("2022-04-02T07:09:29.598Z"),
            EffectiveAt: types.MustNewTimeFromString("2022-04-02T07:09:29.598Z"),
            ID: unifiedgosdk.Pointer("276834ed-0b5e-4910-a729-5f6d232cd9eb"),
            Quantity: unifiedgosdk.Pointer[float64](7.0),
            ReferenceDesignators: []string{},
            UnitOfMeasure: unifiedgosdk.Pointer("EA"),
            UpdatedAt: types.MustNewTimeFromString("2023-04-29T06:08:21.369Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PlmBomline != nil {
        switch res.PlmBomline.Mapped.Type {
            case shared.PlmBomlineMappedTypeMapOfAny:
                // res.PlmBomline.Mapped.MapOfAny is populated
            case shared.PlmBomlineMappedTypeStr:
                // res.PlmBomline.Mapped.Str is populated
            case shared.PlmBomlineMappedTypeNumber:
                // res.PlmBomline.Mapped.Number is populated
            case shared.PlmBomlineMappedTypeBoolean:
                // res.PlmBomline.Mapped.Boolean is populated
            case shared.PlmBomlineMappedTypeArrayOfPlmBomline5:
                // res.PlmBomline.Mapped.ArrayOfPlmBomline5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.CreatePlmBomlineRequest](../../pkg/models/operations/createplmbomlinerequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.CreatePlmBomlineResponse](../../pkg/models/operations/createplmbomlineresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetPlmBomline

Retrieves a single PlmBomline by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getPlmBomline" method="get" path="/plm/{connection_id}/bomline/{id}" -->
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

    res, err := s.Bomline.GetPlmBomline(ctx, operations.GetPlmBomlineRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PlmBomline != nil {
        switch res.PlmBomline.Mapped.Type {
            case shared.PlmBomlineMappedTypeMapOfAny:
                // res.PlmBomline.Mapped.MapOfAny is populated
            case shared.PlmBomlineMappedTypeStr:
                // res.PlmBomline.Mapped.Str is populated
            case shared.PlmBomlineMappedTypeNumber:
                // res.PlmBomline.Mapped.Number is populated
            case shared.PlmBomlineMappedTypeBoolean:
                // res.PlmBomline.Mapped.Boolean is populated
            case shared.PlmBomlineMappedTypeArrayOfPlmBomline5:
                // res.PlmBomline.Mapped.ArrayOfPlmBomline5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `ctx`                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                  | :heavy_check_mark:                                                                     | The context to use for the request.                                                    |
| `request`                                                                              | [operations.GetPlmBomlineRequest](../../pkg/models/operations/getplmbomlinerequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `opts`                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                           | :heavy_minus_sign:                                                                     | The options for this request.                                                          |

### Response

**[*operations.GetPlmBomlineResponse](../../pkg/models/operations/getplmbomlineresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListPlmBomlines

Returns a list of PlmBomlines. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listPlmBomlines" method="get" path="/plm/{connection_id}/bomline" -->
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

    res, err := s.Bomline.ListPlmBomlines(ctx, operations.ListPlmBomlinesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PlmBomlines != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.ListPlmBomlinesRequest](../../pkg/models/operations/listplmbomlinesrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.ListPlmBomlinesResponse](../../pkg/models/operations/listplmbomlinesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchPlmBomline

Updates the PlmBomline identified by `id`. Provide the unified PlmBomline fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchPlmBomline" method="patch" path="/plm/{connection_id}/bomline/{id}" example="plm_bomline" -->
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

    res, err := s.Bomline.PatchPlmBomline(ctx, operations.PatchPlmBomlineRequest{
        PlmBomline: shared.PlmBomline{
            CreatedAt: types.MustNewTimeFromString("2022-04-02T07:09:29.598Z"),
            EffectiveAt: types.MustNewTimeFromString("2022-04-02T07:09:29.598Z"),
            ID: unifiedgosdk.Pointer("e6dcc9f0-3cd7-4344-a032-196111e5d277"),
            Quantity: unifiedgosdk.Pointer[float64](7.0),
            ReferenceDesignators: []string{},
            UnitOfMeasure: unifiedgosdk.Pointer("EA"),
            UpdatedAt: types.MustNewTimeFromString("2023-04-29T06:08:21.370Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PlmBomline != nil {
        switch res.PlmBomline.Mapped.Type {
            case shared.PlmBomlineMappedTypeMapOfAny:
                // res.PlmBomline.Mapped.MapOfAny is populated
            case shared.PlmBomlineMappedTypeStr:
                // res.PlmBomline.Mapped.Str is populated
            case shared.PlmBomlineMappedTypeNumber:
                // res.PlmBomline.Mapped.Number is populated
            case shared.PlmBomlineMappedTypeBoolean:
                // res.PlmBomline.Mapped.Boolean is populated
            case shared.PlmBomlineMappedTypeArrayOfPlmBomline5:
                // res.PlmBomline.Mapped.ArrayOfPlmBomline5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.PatchPlmBomlineRequest](../../pkg/models/operations/patchplmbomlinerequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.PatchPlmBomlineResponse](../../pkg/models/operations/patchplmbomlineresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemovePlmBomline

Deletes the PlmBomline identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removePlmBomline" method="delete" path="/plm/{connection_id}/bomline/{id}" -->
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

    res, err := s.Bomline.RemovePlmBomline(ctx, operations.RemovePlmBomlineRequest{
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

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.RemovePlmBomlineRequest](../../pkg/models/operations/removeplmbomlinerequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.RemovePlmBomlineResponse](../../pkg/models/operations/removeplmbomlineresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdatePlmBomline

Updates the PlmBomline identified by `id`. Provide the unified PlmBomline fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updatePlmBomline" method="put" path="/plm/{connection_id}/bomline/{id}" example="plm_bomline" -->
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

    res, err := s.Bomline.UpdatePlmBomline(ctx, operations.UpdatePlmBomlineRequest{
        PlmBomline: shared.PlmBomline{
            CreatedAt: types.MustNewTimeFromString("2022-04-02T07:09:29.598Z"),
            EffectiveAt: types.MustNewTimeFromString("2022-04-02T07:09:29.598Z"),
            ID: unifiedgosdk.Pointer("e6dcc9f0-3cd7-4344-a032-196111e5d277"),
            Quantity: unifiedgosdk.Pointer[float64](7.0),
            ReferenceDesignators: []string{},
            UnitOfMeasure: unifiedgosdk.Pointer("EA"),
            UpdatedAt: types.MustNewTimeFromString("2023-04-29T06:08:21.370Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PlmBomline != nil {
        switch res.PlmBomline.Mapped.Type {
            case shared.PlmBomlineMappedTypeMapOfAny:
                // res.PlmBomline.Mapped.MapOfAny is populated
            case shared.PlmBomlineMappedTypeStr:
                // res.PlmBomline.Mapped.Str is populated
            case shared.PlmBomlineMappedTypeNumber:
                // res.PlmBomline.Mapped.Number is populated
            case shared.PlmBomlineMappedTypeBoolean:
                // res.PlmBomline.Mapped.Boolean is populated
            case shared.PlmBomlineMappedTypeArrayOfPlmBomline5:
                // res.PlmBomline.Mapped.ArrayOfPlmBomline5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.UpdatePlmBomlineRequest](../../pkg/models/operations/updateplmbomlinerequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.UpdatePlmBomlineResponse](../../pkg/models/operations/updateplmbomlineresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |