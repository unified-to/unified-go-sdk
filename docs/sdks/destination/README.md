# Destination

## Overview

### Available Operations

* [CreateCdpDestination](#createcdpdestination) - Create a destination
* [GetCdpDestination](#getcdpdestination) - Retrieve a destination
* [ListCdpDestinations](#listcdpdestinations) - List all destinations
* [PatchCdpDestination](#patchcdpdestination) - Update a destination
* [RemoveCdpDestination](#removecdpdestination) - Remove a destination
* [UpdateCdpDestination](#updatecdpdestination) - Update a destination

## CreateCdpDestination

Creates a CdpDestination. Provide the unified CdpDestination fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created CdpDestination.

### Example Usage

<!-- UsageSnippet language="go" operationID="createCdpDestination" method="post" path="/cdp/{connection_id}/destination" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Destination.CreateCdpDestination(ctx, operations.CreateCdpDestinationRequest{
        CdpDestination: shared.CdpDestination{},
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpDestination != nil {
        switch res.CdpDestination.Mapped.Type {
            case shared.CdpDestinationMappedTypeMapOfAny:
                // res.CdpDestination.Mapped.MapOfAny is populated
            case shared.CdpDestinationMappedTypeStr:
                // res.CdpDestination.Mapped.Str is populated
            case shared.CdpDestinationMappedTypeNumber:
                // res.CdpDestination.Mapped.Number is populated
            case shared.CdpDestinationMappedTypeBoolean:
                // res.CdpDestination.Mapped.Boolean is populated
            case shared.CdpDestinationMappedTypeArrayOfCdpDestination5:
                // res.CdpDestination.Mapped.ArrayOfCdpDestination5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.CreateCdpDestinationRequest](../../pkg/models/operations/createcdpdestinationrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.CreateCdpDestinationResponse](../../pkg/models/operations/createcdpdestinationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetCdpDestination

Retrieves a single CdpDestination by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getCdpDestination" method="get" path="/cdp/{connection_id}/destination/{id}" -->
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

    res, err := s.Destination.GetCdpDestination(ctx, operations.GetCdpDestinationRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpDestination != nil {
        switch res.CdpDestination.Mapped.Type {
            case shared.CdpDestinationMappedTypeMapOfAny:
                // res.CdpDestination.Mapped.MapOfAny is populated
            case shared.CdpDestinationMappedTypeStr:
                // res.CdpDestination.Mapped.Str is populated
            case shared.CdpDestinationMappedTypeNumber:
                // res.CdpDestination.Mapped.Number is populated
            case shared.CdpDestinationMappedTypeBoolean:
                // res.CdpDestination.Mapped.Boolean is populated
            case shared.CdpDestinationMappedTypeArrayOfCdpDestination5:
                // res.CdpDestination.Mapped.ArrayOfCdpDestination5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.GetCdpDestinationRequest](../../pkg/models/operations/getcdpdestinationrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.GetCdpDestinationResponse](../../pkg/models/operations/getcdpdestinationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListCdpDestinations

Returns a list of CdpDestinations. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listCdpDestinations" method="get" path="/cdp/{connection_id}/destination" -->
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

    res, err := s.Destination.ListCdpDestinations(ctx, operations.ListCdpDestinationsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpDestinations != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.ListCdpDestinationsRequest](../../pkg/models/operations/listcdpdestinationsrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.ListCdpDestinationsResponse](../../pkg/models/operations/listcdpdestinationsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchCdpDestination

Updates the CdpDestination identified by `id`. Provide the unified CdpDestination fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchCdpDestination" method="patch" path="/cdp/{connection_id}/destination/{id}" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Destination.PatchCdpDestination(ctx, operations.PatchCdpDestinationRequest{
        CdpDestination: shared.CdpDestination{},
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpDestination != nil {
        switch res.CdpDestination.Mapped.Type {
            case shared.CdpDestinationMappedTypeMapOfAny:
                // res.CdpDestination.Mapped.MapOfAny is populated
            case shared.CdpDestinationMappedTypeStr:
                // res.CdpDestination.Mapped.Str is populated
            case shared.CdpDestinationMappedTypeNumber:
                // res.CdpDestination.Mapped.Number is populated
            case shared.CdpDestinationMappedTypeBoolean:
                // res.CdpDestination.Mapped.Boolean is populated
            case shared.CdpDestinationMappedTypeArrayOfCdpDestination5:
                // res.CdpDestination.Mapped.ArrayOfCdpDestination5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.PatchCdpDestinationRequest](../../pkg/models/operations/patchcdpdestinationrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.PatchCdpDestinationResponse](../../pkg/models/operations/patchcdpdestinationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveCdpDestination

Deletes the CdpDestination identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeCdpDestination" method="delete" path="/cdp/{connection_id}/destination/{id}" -->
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

    res, err := s.Destination.RemoveCdpDestination(ctx, operations.RemoveCdpDestinationRequest{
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
| `request`                                                                                            | [operations.RemoveCdpDestinationRequest](../../pkg/models/operations/removecdpdestinationrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.RemoveCdpDestinationResponse](../../pkg/models/operations/removecdpdestinationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateCdpDestination

Updates the CdpDestination identified by `id`. Provide the unified CdpDestination fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateCdpDestination" method="put" path="/cdp/{connection_id}/destination/{id}" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Destination.UpdateCdpDestination(ctx, operations.UpdateCdpDestinationRequest{
        CdpDestination: shared.CdpDestination{},
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpDestination != nil {
        switch res.CdpDestination.Mapped.Type {
            case shared.CdpDestinationMappedTypeMapOfAny:
                // res.CdpDestination.Mapped.MapOfAny is populated
            case shared.CdpDestinationMappedTypeStr:
                // res.CdpDestination.Mapped.Str is populated
            case shared.CdpDestinationMappedTypeNumber:
                // res.CdpDestination.Mapped.Number is populated
            case shared.CdpDestinationMappedTypeBoolean:
                // res.CdpDestination.Mapped.Boolean is populated
            case shared.CdpDestinationMappedTypeArrayOfCdpDestination5:
                // res.CdpDestination.Mapped.ArrayOfCdpDestination5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.UpdateCdpDestinationRequest](../../pkg/models/operations/updatecdpdestinationrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.UpdateCdpDestinationResponse](../../pkg/models/operations/updatecdpdestinationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |