# Envvar

## Overview

### Available Operations

* [CreateComputeEnvvar](#createcomputeenvvar) - Create an envvar
* [GetComputeEnvvar](#getcomputeenvvar) - Retrieve an envvar
* [ListComputeEnvvars](#listcomputeenvvars) - List all envvars
* [PatchComputeEnvvar](#patchcomputeenvvar) - Update an envvar
* [RemoveComputeEnvvar](#removecomputeenvvar) - Remove an envvar
* [UpdateComputeEnvvar](#updatecomputeenvvar) - Update an envvar

## CreateComputeEnvvar

Creates a ComputeEnvvar. Provide the unified ComputeEnvvar fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created ComputeEnvvar.

### Example Usage

<!-- UsageSnippet language="go" operationID="createComputeEnvvar" method="post" path="/compute/{connection_id}/envvar" example="compute_envvar" -->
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

    res, err := s.Envvar.CreateComputeEnvvar(ctx, operations.CreateComputeEnvvarRequest{
        ComputeEnvvar: shared.ComputeEnvvar{
            CreatedAt: types.MustNewTimeFromString("2021-08-16T07:52:27.306Z"),
            Environments: []shared.PropertyComputeEnvvarEnvironments{
                shared.PropertyComputeEnvvarEnvironmentsPreview,
            },
            ID: unifiedgosdk.Pointer("2e8b4822-252e-48b1-80ab-944fc4e8c4d3"),
            IsSecret: unifiedgosdk.Pointer(true),
            Metadata: []shared.ComputeMetadata{},
            Name: unifiedgosdk.Pointer("CLAMO_TOLLO"),
            UpdatedAt: types.MustNewTimeFromString("2025-08-21T22:58:42.890Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeEnvvar != nil {
        switch res.ComputeEnvvar.Mapped.Type {
            case shared.ComputeEnvvarMappedTypeMapOfAny:
                // res.ComputeEnvvar.Mapped.MapOfAny is populated
            case shared.ComputeEnvvarMappedTypeStr:
                // res.ComputeEnvvar.Mapped.Str is populated
            case shared.ComputeEnvvarMappedTypeNumber:
                // res.ComputeEnvvar.Mapped.Number is populated
            case shared.ComputeEnvvarMappedTypeBoolean:
                // res.ComputeEnvvar.Mapped.Boolean is populated
            case shared.ComputeEnvvarMappedTypeArrayOfComputeEnvvar5:
                // res.ComputeEnvvar.Mapped.ArrayOfComputeEnvvar5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.CreateComputeEnvvarRequest](../../pkg/models/operations/createcomputeenvvarrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.CreateComputeEnvvarResponse](../../pkg/models/operations/createcomputeenvvarresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetComputeEnvvar

Retrieves a single ComputeEnvvar by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getComputeEnvvar" method="get" path="/compute/{connection_id}/envvar/{id}" -->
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

    res, err := s.Envvar.GetComputeEnvvar(ctx, operations.GetComputeEnvvarRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeEnvvar != nil {
        switch res.ComputeEnvvar.Mapped.Type {
            case shared.ComputeEnvvarMappedTypeMapOfAny:
                // res.ComputeEnvvar.Mapped.MapOfAny is populated
            case shared.ComputeEnvvarMappedTypeStr:
                // res.ComputeEnvvar.Mapped.Str is populated
            case shared.ComputeEnvvarMappedTypeNumber:
                // res.ComputeEnvvar.Mapped.Number is populated
            case shared.ComputeEnvvarMappedTypeBoolean:
                // res.ComputeEnvvar.Mapped.Boolean is populated
            case shared.ComputeEnvvarMappedTypeArrayOfComputeEnvvar5:
                // res.ComputeEnvvar.Mapped.ArrayOfComputeEnvvar5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.GetComputeEnvvarRequest](../../pkg/models/operations/getcomputeenvvarrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.GetComputeEnvvarResponse](../../pkg/models/operations/getcomputeenvvarresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListComputeEnvvars

Returns a list of ComputeEnvvars. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listComputeEnvvars" method="get" path="/compute/{connection_id}/envvar" -->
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

    res, err := s.Envvar.ListComputeEnvvars(ctx, operations.ListComputeEnvvarsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeEnvvars != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.ListComputeEnvvarsRequest](../../pkg/models/operations/listcomputeenvvarsrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.ListComputeEnvvarsResponse](../../pkg/models/operations/listcomputeenvvarsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchComputeEnvvar

Updates the ComputeEnvvar identified by `id`. Provide the unified ComputeEnvvar fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchComputeEnvvar" method="patch" path="/compute/{connection_id}/envvar/{id}" example="compute_envvar" -->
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

    res, err := s.Envvar.PatchComputeEnvvar(ctx, operations.PatchComputeEnvvarRequest{
        ComputeEnvvar: shared.ComputeEnvvar{
            CreatedAt: types.MustNewTimeFromString("2021-08-16T07:52:27.306Z"),
            Environments: []shared.PropertyComputeEnvvarEnvironments{
                shared.PropertyComputeEnvvarEnvironmentsPreview,
            },
            ID: unifiedgosdk.Pointer("9d158855-0dd8-4fb9-ac6e-405361a3df9b"),
            IsSecret: unifiedgosdk.Pointer(true),
            Metadata: []shared.ComputeMetadata{},
            Name: unifiedgosdk.Pointer("CLAMO_TOLLO"),
            UpdatedAt: types.MustNewTimeFromString("2025-08-21T22:58:42.893Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeEnvvar != nil {
        switch res.ComputeEnvvar.Mapped.Type {
            case shared.ComputeEnvvarMappedTypeMapOfAny:
                // res.ComputeEnvvar.Mapped.MapOfAny is populated
            case shared.ComputeEnvvarMappedTypeStr:
                // res.ComputeEnvvar.Mapped.Str is populated
            case shared.ComputeEnvvarMappedTypeNumber:
                // res.ComputeEnvvar.Mapped.Number is populated
            case shared.ComputeEnvvarMappedTypeBoolean:
                // res.ComputeEnvvar.Mapped.Boolean is populated
            case shared.ComputeEnvvarMappedTypeArrayOfComputeEnvvar5:
                // res.ComputeEnvvar.Mapped.ArrayOfComputeEnvvar5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.PatchComputeEnvvarRequest](../../pkg/models/operations/patchcomputeenvvarrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.PatchComputeEnvvarResponse](../../pkg/models/operations/patchcomputeenvvarresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveComputeEnvvar

Deletes the ComputeEnvvar identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeComputeEnvvar" method="delete" path="/compute/{connection_id}/envvar/{id}" -->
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

    res, err := s.Envvar.RemoveComputeEnvvar(ctx, operations.RemoveComputeEnvvarRequest{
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
| `request`                                                                                          | [operations.RemoveComputeEnvvarRequest](../../pkg/models/operations/removecomputeenvvarrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.RemoveComputeEnvvarResponse](../../pkg/models/operations/removecomputeenvvarresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateComputeEnvvar

Updates the ComputeEnvvar identified by `id`. Provide the unified ComputeEnvvar fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateComputeEnvvar" method="put" path="/compute/{connection_id}/envvar/{id}" example="compute_envvar" -->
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

    res, err := s.Envvar.UpdateComputeEnvvar(ctx, operations.UpdateComputeEnvvarRequest{
        ComputeEnvvar: shared.ComputeEnvvar{
            CreatedAt: types.MustNewTimeFromString("2021-08-16T07:52:27.306Z"),
            Environments: []shared.PropertyComputeEnvvarEnvironments{
                shared.PropertyComputeEnvvarEnvironmentsPreview,
            },
            ID: unifiedgosdk.Pointer("9d158855-0dd8-4fb9-ac6e-405361a3df9b"),
            IsSecret: unifiedgosdk.Pointer(true),
            Metadata: []shared.ComputeMetadata{},
            Name: unifiedgosdk.Pointer("CLAMO_TOLLO"),
            UpdatedAt: types.MustNewTimeFromString("2025-08-21T22:58:42.893Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeEnvvar != nil {
        switch res.ComputeEnvvar.Mapped.Type {
            case shared.ComputeEnvvarMappedTypeMapOfAny:
                // res.ComputeEnvvar.Mapped.MapOfAny is populated
            case shared.ComputeEnvvarMappedTypeStr:
                // res.ComputeEnvvar.Mapped.Str is populated
            case shared.ComputeEnvvarMappedTypeNumber:
                // res.ComputeEnvvar.Mapped.Number is populated
            case shared.ComputeEnvvarMappedTypeBoolean:
                // res.ComputeEnvvar.Mapped.Boolean is populated
            case shared.ComputeEnvvarMappedTypeArrayOfComputeEnvvar5:
                // res.ComputeEnvvar.Mapped.ArrayOfComputeEnvvar5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.UpdateComputeEnvvarRequest](../../pkg/models/operations/updatecomputeenvvarrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.UpdateComputeEnvvarResponse](../../pkg/models/operations/updatecomputeenvvarresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |