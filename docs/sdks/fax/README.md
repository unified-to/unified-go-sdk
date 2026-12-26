# Fax

## Overview

### Available Operations

* [CreateUcFax](#createucfax) - Create a fax
* [GetUcFax](#getucfax) - Retrieve a fax
* [ListUcFaxes](#listucfaxes) - List all faxes
* [RemoveUcFax](#removeucfax) - Remove a fax

## CreateUcFax

Creates a UcFax. Provide the unified UcFax fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created UcFax.

### Example Usage

<!-- UsageSnippet language="go" operationID="createUcFax" method="post" path="/uc/{connection_id}/fax" example="uc_fax" -->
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

    res, err := s.Fax.CreateUcFax(ctx, operations.CreateUcFaxRequest{
        UcFax: shared.UcFax{
            CostAmount: unifiedgosdk.Pointer[float64](1.8536),
            CreatedAt: types.MustNewTimeFromString("2022-10-25T13:37:51.431Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            FromTelephone: unifiedgosdk.Pointer("+15108540908"),
            ID: unifiedgosdk.Pointer("59f9f83c-e020-4513-bfb0-a76d0bacd5af"),
            MediaURL: unifiedgosdk.Pointer("https://pitiful-stranger.net/"),
            Metadata: []shared.UcMetadata{},
            Pages: unifiedgosdk.Pointer[float64](10.0),
            Status: shared.UcFaxStatusDelivered.ToPointer(),
            ToTelephone: unifiedgosdk.Pointer("+13999866972"),
            Type: shared.UcFaxTypeInbound.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2023-04-21T11:50:52.163Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.UcFax != nil {
        switch res.UcFax.Mapped.Type {
            case shared.UcFaxMappedTypeMapOfAny:
                // res.UcFax.Mapped.MapOfAny is populated
            case shared.UcFaxMappedTypeStr:
                // res.UcFax.Mapped.Str is populated
            case shared.UcFaxMappedTypeNumber:
                // res.UcFax.Mapped.Number is populated
            case shared.UcFaxMappedTypeBoolean:
                // res.UcFax.Mapped.Boolean is populated
            case shared.UcFaxMappedTypeArrayOfUcFax5:
                // res.UcFax.Mapped.ArrayOfUcFax5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `ctx`                                                                              | [context.Context](https://pkg.go.dev/context#Context)                              | :heavy_check_mark:                                                                 | The context to use for the request.                                                |
| `request`                                                                          | [operations.CreateUcFaxRequest](../../pkg/models/operations/createucfaxrequest.md) | :heavy_check_mark:                                                                 | The request object to use for the request.                                         |
| `opts`                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                       | :heavy_minus_sign:                                                                 | The options for this request.                                                      |

### Response

**[*operations.CreateUcFaxResponse](../../pkg/models/operations/createucfaxresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetUcFax

Retrieves a single UcFax by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getUcFax" method="get" path="/uc/{connection_id}/fax/{id}" -->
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

    res, err := s.Fax.GetUcFax(ctx, operations.GetUcFaxRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.UcFax != nil {
        switch res.UcFax.Mapped.Type {
            case shared.UcFaxMappedTypeMapOfAny:
                // res.UcFax.Mapped.MapOfAny is populated
            case shared.UcFaxMappedTypeStr:
                // res.UcFax.Mapped.Str is populated
            case shared.UcFaxMappedTypeNumber:
                // res.UcFax.Mapped.Number is populated
            case shared.UcFaxMappedTypeBoolean:
                // res.UcFax.Mapped.Boolean is populated
            case shared.UcFaxMappedTypeArrayOfUcFax5:
                // res.UcFax.Mapped.ArrayOfUcFax5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                    | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `ctx`                                                                        | [context.Context](https://pkg.go.dev/context#Context)                        | :heavy_check_mark:                                                           | The context to use for the request.                                          |
| `request`                                                                    | [operations.GetUcFaxRequest](../../pkg/models/operations/getucfaxrequest.md) | :heavy_check_mark:                                                           | The request object to use for the request.                                   |
| `opts`                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                 | :heavy_minus_sign:                                                           | The options for this request.                                                |

### Response

**[*operations.GetUcFaxResponse](../../pkg/models/operations/getucfaxresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListUcFaxes

Returns a list of UcFaxes. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listUcFaxes" method="get" path="/uc/{connection_id}/fax" -->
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

    res, err := s.Fax.ListUcFaxes(ctx, operations.ListUcFaxesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.UcFaxes != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `ctx`                                                                              | [context.Context](https://pkg.go.dev/context#Context)                              | :heavy_check_mark:                                                                 | The context to use for the request.                                                |
| `request`                                                                          | [operations.ListUcFaxesRequest](../../pkg/models/operations/listucfaxesrequest.md) | :heavy_check_mark:                                                                 | The request object to use for the request.                                         |
| `opts`                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                       | :heavy_minus_sign:                                                                 | The options for this request.                                                      |

### Response

**[*operations.ListUcFaxesResponse](../../pkg/models/operations/listucfaxesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveUcFax

Deletes the UcFax identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeUcFax" method="delete" path="/uc/{connection_id}/fax/{id}" -->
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

    res, err := s.Fax.RemoveUcFax(ctx, operations.RemoveUcFaxRequest{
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

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `ctx`                                                                              | [context.Context](https://pkg.go.dev/context#Context)                              | :heavy_check_mark:                                                                 | The context to use for the request.                                                |
| `request`                                                                          | [operations.RemoveUcFaxRequest](../../pkg/models/operations/removeucfaxrequest.md) | :heavy_check_mark:                                                                 | The request object to use for the request.                                         |
| `opts`                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                       | :heavy_minus_sign:                                                                 | The options for this request.                                                      |

### Response

**[*operations.RemoveUcFaxResponse](../../pkg/models/operations/removeucfaxresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |