# Change

## Overview

### Available Operations

* [CreatePlmChange](#createplmchange) - Create a change
* [GetPlmChange](#getplmchange) - Retrieve a change
* [GetTaskChange](#gettaskchange) - Retrieve a change
* [ListPlmChanges](#listplmchanges) - List all changes
* [ListTaskChanges](#listtaskchanges) - List all changes
* [PatchPlmChange](#patchplmchange) - Update a change
* [UpdatePlmChange](#updateplmchange) - Update a change

## CreatePlmChange

Creates a PlmChange. Provide the unified PlmChange fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PlmChange.

### Example Usage

<!-- UsageSnippet language="go" operationID="createPlmChange" method="post" path="/plm/{connection_id}/change" example="plm_change" -->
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

    res, err := s.Change.CreatePlmChange(ctx, operations.CreatePlmChangeRequest{
        PlmChange: shared.PlmChange{
            AffectedItems: []shared.PlmAffectedItem{},
            CreatedAt: types.MustNewTimeFromString("2021-08-02T05:58:32.287Z"),
            Description: unifiedgosdk.Pointer("Adipiscor callide caelestis vigilo."),
            ID: unifiedgosdk.Pointer("ada680f3-108d-4a80-a52f-985d46176c12"),
            Metadata: []shared.PlmMetadata{},
            Name: unifiedgosdk.Pointer("Update planula"),
            Number: unifiedgosdk.Pointer("ECO-6591"),
            Priority: unifiedgosdk.Pointer("Medium"),
            Status: shared.PlmChangeStatusInReview.ToPointer(),
            Type: shared.PlmChangeTypeOrder.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-11-06T07:53:31.485Z"),
            URL: unifiedgosdk.Pointer("https://candid-integer.org/"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PlmChange != nil {
        switch res.PlmChange.Mapped.Type {
            case shared.PlmChangeMappedTypeMapOfAny:
                // res.PlmChange.Mapped.MapOfAny is populated
            case shared.PlmChangeMappedTypeStr:
                // res.PlmChange.Mapped.Str is populated
            case shared.PlmChangeMappedTypeNumber:
                // res.PlmChange.Mapped.Number is populated
            case shared.PlmChangeMappedTypeBoolean:
                // res.PlmChange.Mapped.Boolean is populated
            case shared.PlmChangeMappedTypeArrayOfPlmChange5:
                // res.PlmChange.Mapped.ArrayOfPlmChange5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.CreatePlmChangeRequest](../../pkg/models/operations/createplmchangerequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.CreatePlmChangeResponse](../../pkg/models/operations/createplmchangeresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetPlmChange

Retrieves a single PlmChange by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getPlmChange" method="get" path="/plm/{connection_id}/change/{id}" -->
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

    res, err := s.Change.GetPlmChange(ctx, operations.GetPlmChangeRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PlmChange != nil {
        switch res.PlmChange.Mapped.Type {
            case shared.PlmChangeMappedTypeMapOfAny:
                // res.PlmChange.Mapped.MapOfAny is populated
            case shared.PlmChangeMappedTypeStr:
                // res.PlmChange.Mapped.Str is populated
            case shared.PlmChangeMappedTypeNumber:
                // res.PlmChange.Mapped.Number is populated
            case shared.PlmChangeMappedTypeBoolean:
                // res.PlmChange.Mapped.Boolean is populated
            case shared.PlmChangeMappedTypeArrayOfPlmChange5:
                // res.PlmChange.Mapped.ArrayOfPlmChange5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                            | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `ctx`                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                | :heavy_check_mark:                                                                   | The context to use for the request.                                                  |
| `request`                                                                            | [operations.GetPlmChangeRequest](../../pkg/models/operations/getplmchangerequest.md) | :heavy_check_mark:                                                                   | The request object to use for the request.                                           |
| `opts`                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                         | :heavy_minus_sign:                                                                   | The options for this request.                                                        |

### Response

**[*operations.GetPlmChangeResponse](../../pkg/models/operations/getplmchangeresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetTaskChange

Retrieves a single TaskChange by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getTaskChange" method="get" path="/task/{connection_id}/change/{id}" -->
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

    res, err := s.Change.GetTaskChange(ctx, operations.GetTaskChangeRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.TaskChange != nil {
        switch res.TaskChange.Mapped.Type {
            case shared.TaskChangeMappedTypeMapOfAny:
                // res.TaskChange.Mapped.MapOfAny is populated
            case shared.TaskChangeMappedTypeStr:
                // res.TaskChange.Mapped.Str is populated
            case shared.TaskChangeMappedTypeNumber:
                // res.TaskChange.Mapped.Number is populated
            case shared.TaskChangeMappedTypeBoolean:
                // res.TaskChange.Mapped.Boolean is populated
            case shared.TaskChangeMappedTypeArrayOfTaskChange5:
                // res.TaskChange.Mapped.ArrayOfTaskChange5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `ctx`                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                  | :heavy_check_mark:                                                                     | The context to use for the request.                                                    |
| `request`                                                                              | [operations.GetTaskChangeRequest](../../pkg/models/operations/gettaskchangerequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `opts`                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                           | :heavy_minus_sign:                                                                     | The options for this request.                                                          |

### Response

**[*operations.GetTaskChangeResponse](../../pkg/models/operations/gettaskchangeresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListPlmChanges

Returns a list of PlmChanges. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listPlmChanges" method="get" path="/plm/{connection_id}/change" -->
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

    res, err := s.Change.ListPlmChanges(ctx, operations.ListPlmChangesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PlmChanges != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.ListPlmChangesRequest](../../pkg/models/operations/listplmchangesrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.ListPlmChangesResponse](../../pkg/models/operations/listplmchangesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListTaskChanges

Returns a list of TaskChanges. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listTaskChanges" method="get" path="/task/{connection_id}/change" -->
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

    res, err := s.Change.ListTaskChanges(ctx, operations.ListTaskChangesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.TaskChanges != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.ListTaskChangesRequest](../../pkg/models/operations/listtaskchangesrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.ListTaskChangesResponse](../../pkg/models/operations/listtaskchangesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchPlmChange

Updates the PlmChange identified by `id`. Provide the unified PlmChange fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchPlmChange" method="patch" path="/plm/{connection_id}/change/{id}" example="plm_change" -->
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

    res, err := s.Change.PatchPlmChange(ctx, operations.PatchPlmChangeRequest{
        PlmChange: shared.PlmChange{
            AffectedItems: []shared.PlmAffectedItem{},
            CreatedAt: types.MustNewTimeFromString("2021-08-02T05:58:32.287Z"),
            Description: unifiedgosdk.Pointer("Adipiscor callide caelestis vigilo."),
            ID: unifiedgosdk.Pointer("3ef3ef76-2e4d-4e6c-889d-84d27dc1fb62"),
            Metadata: []shared.PlmMetadata{},
            Name: unifiedgosdk.Pointer("Update planula"),
            Number: unifiedgosdk.Pointer("ECO-6591"),
            Priority: unifiedgosdk.Pointer("Medium"),
            Status: shared.PlmChangeStatusInReview.ToPointer(),
            Type: shared.PlmChangeTypeOrder.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-11-06T07:53:31.494Z"),
            URL: unifiedgosdk.Pointer("https://candid-integer.org/"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PlmChange != nil {
        switch res.PlmChange.Mapped.Type {
            case shared.PlmChangeMappedTypeMapOfAny:
                // res.PlmChange.Mapped.MapOfAny is populated
            case shared.PlmChangeMappedTypeStr:
                // res.PlmChange.Mapped.Str is populated
            case shared.PlmChangeMappedTypeNumber:
                // res.PlmChange.Mapped.Number is populated
            case shared.PlmChangeMappedTypeBoolean:
                // res.PlmChange.Mapped.Boolean is populated
            case shared.PlmChangeMappedTypeArrayOfPlmChange5:
                // res.PlmChange.Mapped.ArrayOfPlmChange5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.PatchPlmChangeRequest](../../pkg/models/operations/patchplmchangerequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.PatchPlmChangeResponse](../../pkg/models/operations/patchplmchangeresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdatePlmChange

Updates the PlmChange identified by `id`. Provide the unified PlmChange fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updatePlmChange" method="put" path="/plm/{connection_id}/change/{id}" example="plm_change" -->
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

    res, err := s.Change.UpdatePlmChange(ctx, operations.UpdatePlmChangeRequest{
        PlmChange: shared.PlmChange{
            AffectedItems: []shared.PlmAffectedItem{},
            CreatedAt: types.MustNewTimeFromString("2021-08-02T05:58:32.287Z"),
            Description: unifiedgosdk.Pointer("Adipiscor callide caelestis vigilo."),
            ID: unifiedgosdk.Pointer("3ef3ef76-2e4d-4e6c-889d-84d27dc1fb62"),
            Metadata: []shared.PlmMetadata{},
            Name: unifiedgosdk.Pointer("Update planula"),
            Number: unifiedgosdk.Pointer("ECO-6591"),
            Priority: unifiedgosdk.Pointer("Medium"),
            Status: shared.PlmChangeStatusInReview.ToPointer(),
            Type: shared.PlmChangeTypeOrder.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-11-06T07:53:31.494Z"),
            URL: unifiedgosdk.Pointer("https://candid-integer.org/"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PlmChange != nil {
        switch res.PlmChange.Mapped.Type {
            case shared.PlmChangeMappedTypeMapOfAny:
                // res.PlmChange.Mapped.MapOfAny is populated
            case shared.PlmChangeMappedTypeStr:
                // res.PlmChange.Mapped.Str is populated
            case shared.PlmChangeMappedTypeNumber:
                // res.PlmChange.Mapped.Number is populated
            case shared.PlmChangeMappedTypeBoolean:
                // res.PlmChange.Mapped.Boolean is populated
            case shared.PlmChangeMappedTypeArrayOfPlmChange5:
                // res.PlmChange.Mapped.ArrayOfPlmChange5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.UpdatePlmChangeRequest](../../pkg/models/operations/updateplmchangerequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.UpdatePlmChangeResponse](../../pkg/models/operations/updateplmchangeresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |