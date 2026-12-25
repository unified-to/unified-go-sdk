# Source

## Overview

### Available Operations

* [CreateCdpSource](#createcdpsource) - Create a source
* [GetCdpSource](#getcdpsource) - Retrieve a source
* [ListCdpSources](#listcdpsources) - List all sources
* [PatchCdpSource](#patchcdpsource) - Update a source
* [RemoveCdpSource](#removecdpsource) - Remove a source
* [UpdateCdpSource](#updatecdpsource) - Update a source

## CreateCdpSource

Creates a CdpSource. Provide the unified CdpSource fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created CdpSource.

### Example Usage

<!-- UsageSnippet language="go" operationID="createCdpSource" method="post" path="/cdp/{connection_id}/source" -->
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

    res, err := s.Source.CreateCdpSource(ctx, operations.CreateCdpSourceRequest{
        CdpSource: shared.CdpSource{},
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpSource != nil {
        switch res.CdpSource.Mapped.Type {
            case shared.CdpSourceMappedTypeMapOfAny:
                // res.CdpSource.Mapped.MapOfAny is populated
            case shared.CdpSourceMappedTypeStr:
                // res.CdpSource.Mapped.Str is populated
            case shared.CdpSourceMappedTypeNumber:
                // res.CdpSource.Mapped.Number is populated
            case shared.CdpSourceMappedTypeBoolean:
                // res.CdpSource.Mapped.Boolean is populated
            case shared.CdpSourceMappedTypeArrayOfCdpSource5:
                // res.CdpSource.Mapped.ArrayOfCdpSource5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.CreateCdpSourceRequest](../../pkg/models/operations/createcdpsourcerequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.CreateCdpSourceResponse](../../pkg/models/operations/createcdpsourceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetCdpSource

Retrieves a single CdpSource by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getCdpSource" method="get" path="/cdp/{connection_id}/source/{id}" -->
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

    res, err := s.Source.GetCdpSource(ctx, operations.GetCdpSourceRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpSource != nil {
        switch res.CdpSource.Mapped.Type {
            case shared.CdpSourceMappedTypeMapOfAny:
                // res.CdpSource.Mapped.MapOfAny is populated
            case shared.CdpSourceMappedTypeStr:
                // res.CdpSource.Mapped.Str is populated
            case shared.CdpSourceMappedTypeNumber:
                // res.CdpSource.Mapped.Number is populated
            case shared.CdpSourceMappedTypeBoolean:
                // res.CdpSource.Mapped.Boolean is populated
            case shared.CdpSourceMappedTypeArrayOfCdpSource5:
                // res.CdpSource.Mapped.ArrayOfCdpSource5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                            | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `ctx`                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                | :heavy_check_mark:                                                                   | The context to use for the request.                                                  |
| `request`                                                                            | [operations.GetCdpSourceRequest](../../pkg/models/operations/getcdpsourcerequest.md) | :heavy_check_mark:                                                                   | The request object to use for the request.                                           |
| `opts`                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                         | :heavy_minus_sign:                                                                   | The options for this request.                                                        |

### Response

**[*operations.GetCdpSourceResponse](../../pkg/models/operations/getcdpsourceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListCdpSources

Returns a list of CdpSources. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listCdpSources" method="get" path="/cdp/{connection_id}/source" -->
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

    res, err := s.Source.ListCdpSources(ctx, operations.ListCdpSourcesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpSources != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.ListCdpSourcesRequest](../../pkg/models/operations/listcdpsourcesrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.ListCdpSourcesResponse](../../pkg/models/operations/listcdpsourcesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchCdpSource

Updates the CdpSource identified by `id`. Provide the unified CdpSource fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchCdpSource" method="patch" path="/cdp/{connection_id}/source/{id}" -->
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

    res, err := s.Source.PatchCdpSource(ctx, operations.PatchCdpSourceRequest{
        CdpSource: shared.CdpSource{},
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpSource != nil {
        switch res.CdpSource.Mapped.Type {
            case shared.CdpSourceMappedTypeMapOfAny:
                // res.CdpSource.Mapped.MapOfAny is populated
            case shared.CdpSourceMappedTypeStr:
                // res.CdpSource.Mapped.Str is populated
            case shared.CdpSourceMappedTypeNumber:
                // res.CdpSource.Mapped.Number is populated
            case shared.CdpSourceMappedTypeBoolean:
                // res.CdpSource.Mapped.Boolean is populated
            case shared.CdpSourceMappedTypeArrayOfCdpSource5:
                // res.CdpSource.Mapped.ArrayOfCdpSource5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.PatchCdpSourceRequest](../../pkg/models/operations/patchcdpsourcerequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.PatchCdpSourceResponse](../../pkg/models/operations/patchcdpsourceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveCdpSource

Deletes the CdpSource identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeCdpSource" method="delete" path="/cdp/{connection_id}/source/{id}" -->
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

    res, err := s.Source.RemoveCdpSource(ctx, operations.RemoveCdpSourceRequest{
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

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.RemoveCdpSourceRequest](../../pkg/models/operations/removecdpsourcerequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.RemoveCdpSourceResponse](../../pkg/models/operations/removecdpsourceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateCdpSource

Updates the CdpSource identified by `id`. Provide the unified CdpSource fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateCdpSource" method="put" path="/cdp/{connection_id}/source/{id}" -->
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

    res, err := s.Source.UpdateCdpSource(ctx, operations.UpdateCdpSourceRequest{
        CdpSource: shared.CdpSource{},
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpSource != nil {
        switch res.CdpSource.Mapped.Type {
            case shared.CdpSourceMappedTypeMapOfAny:
                // res.CdpSource.Mapped.MapOfAny is populated
            case shared.CdpSourceMappedTypeStr:
                // res.CdpSource.Mapped.Str is populated
            case shared.CdpSourceMappedTypeNumber:
                // res.CdpSource.Mapped.Number is populated
            case shared.CdpSourceMappedTypeBoolean:
                // res.CdpSource.Mapped.Boolean is populated
            case shared.CdpSourceMappedTypeArrayOfCdpSource5:
                // res.CdpSource.Mapped.ArrayOfCdpSource5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.UpdateCdpSourceRequest](../../pkg/models/operations/updatecdpsourcerequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.UpdateCdpSourceResponse](../../pkg/models/operations/updatecdpsourceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |