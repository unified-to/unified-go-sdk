# Action

## Overview

### Available Operations

* [CreateQmsAction](#createqmsaction) - Create an action
* [GetQmsAction](#getqmsaction) - Retrieve an action
* [ListQmsActions](#listqmsactions) - List all actions
* [PatchQmsAction](#patchqmsaction) - Update an action
* [UpdateQmsAction](#updateqmsaction) - Update an action

## CreateQmsAction

Creates a QmsAction. Provide the unified QmsAction fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created QmsAction.

### Example Usage

<!-- UsageSnippet language="go" operationID="createQmsAction" method="post" path="/qms/{connection_id}/action" example="qms_action" -->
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

    res, err := s.Action.CreateQmsAction(ctx, operations.CreateQmsActionRequest{
        QmsAction: shared.QmsAction{
            AffectedItems: []shared.QmsAffectedItem{},
            CreatedAt: types.MustNewTimeFromString("2022-03-07T03:01:29.933Z"),
            Description: unifiedgosdk.Pointer("Apparatus aegre ascisco color fugit cunctatio attollo vestrum amaritudo."),
            DueAt: types.MustNewTimeFromString("2022-04-25T11:37:43.155Z"),
            FileIds: []string{},
            ID: unifiedgosdk.Pointer("28ad4d1c-2549-40c3-9738-f6a9fe8abd1c"),
            IssueIds: []string{},
            LifecycleState: unifiedgosdk.Pointer("Cancelled"),
            Metadata: []shared.QmsMetadata{},
            Name: unifiedgosdk.Pointer("Add inspection step"),
            Number: unifiedgosdk.Pointer("CAPA-6268"),
            OriginalType: unifiedgosdk.Pointer("Corrective Action"),
            Priority: unifiedgosdk.Pointer("Medium"),
            RootCause: unifiedgosdk.Pointer("Worn tooling"),
            Status: shared.QmsActionStatusCancelled.ToPointer(),
            Type: shared.QmsActionTypeCorrective.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2025-03-15T09:08:32.424Z"),
            URL: unifiedgosdk.Pointer("https://scientific-kiss.biz"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.QmsAction != nil {
        switch res.QmsAction.Mapped.Type {
            case shared.QmsActionMappedTypeMapOfAny:
                // res.QmsAction.Mapped.MapOfAny is populated
            case shared.QmsActionMappedTypeStr:
                // res.QmsAction.Mapped.Str is populated
            case shared.QmsActionMappedTypeNumber:
                // res.QmsAction.Mapped.Number is populated
            case shared.QmsActionMappedTypeBoolean:
                // res.QmsAction.Mapped.Boolean is populated
            case shared.QmsActionMappedTypeArrayOfQmsAction5:
                // res.QmsAction.Mapped.ArrayOfQmsAction5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.CreateQmsActionRequest](../../pkg/models/operations/createqmsactionrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.CreateQmsActionResponse](../../pkg/models/operations/createqmsactionresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetQmsAction

Retrieves a single QmsAction by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getQmsAction" method="get" path="/qms/{connection_id}/action/{id}" -->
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

    res, err := s.Action.GetQmsAction(ctx, operations.GetQmsActionRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.QmsAction != nil {
        switch res.QmsAction.Mapped.Type {
            case shared.QmsActionMappedTypeMapOfAny:
                // res.QmsAction.Mapped.MapOfAny is populated
            case shared.QmsActionMappedTypeStr:
                // res.QmsAction.Mapped.Str is populated
            case shared.QmsActionMappedTypeNumber:
                // res.QmsAction.Mapped.Number is populated
            case shared.QmsActionMappedTypeBoolean:
                // res.QmsAction.Mapped.Boolean is populated
            case shared.QmsActionMappedTypeArrayOfQmsAction5:
                // res.QmsAction.Mapped.ArrayOfQmsAction5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                            | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `ctx`                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                | :heavy_check_mark:                                                                   | The context to use for the request.                                                  |
| `request`                                                                            | [operations.GetQmsActionRequest](../../pkg/models/operations/getqmsactionrequest.md) | :heavy_check_mark:                                                                   | The request object to use for the request.                                           |
| `opts`                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                         | :heavy_minus_sign:                                                                   | The options for this request.                                                        |

### Response

**[*operations.GetQmsActionResponse](../../pkg/models/operations/getqmsactionresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListQmsActions

Returns a list of QmsActions. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listQmsActions" method="get" path="/qms/{connection_id}/action" -->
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

    res, err := s.Action.ListQmsActions(ctx, operations.ListQmsActionsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.QmsActions != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.ListQmsActionsRequest](../../pkg/models/operations/listqmsactionsrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.ListQmsActionsResponse](../../pkg/models/operations/listqmsactionsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchQmsAction

Updates the QmsAction identified by `id`. Provide the unified QmsAction fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchQmsAction" method="patch" path="/qms/{connection_id}/action/{id}" example="qms_action" -->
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

    res, err := s.Action.PatchQmsAction(ctx, operations.PatchQmsActionRequest{
        QmsAction: shared.QmsAction{
            AffectedItems: []shared.QmsAffectedItem{},
            CreatedAt: types.MustNewTimeFromString("2022-03-07T03:01:29.933Z"),
            Description: unifiedgosdk.Pointer("Apparatus aegre ascisco color fugit cunctatio attollo vestrum amaritudo."),
            DueAt: types.MustNewTimeFromString("2022-04-25T11:37:43.155Z"),
            FileIds: []string{},
            ID: unifiedgosdk.Pointer("c2ada24c-fe83-445e-bf09-3d526c8ef6c4"),
            IssueIds: []string{},
            LifecycleState: unifiedgosdk.Pointer("Cancelled"),
            Metadata: []shared.QmsMetadata{},
            Name: unifiedgosdk.Pointer("Add inspection step"),
            Number: unifiedgosdk.Pointer("CAPA-6268"),
            OriginalType: unifiedgosdk.Pointer("Corrective Action"),
            Priority: unifiedgosdk.Pointer("Medium"),
            RootCause: unifiedgosdk.Pointer("Worn tooling"),
            Status: shared.QmsActionStatusCancelled.ToPointer(),
            Type: shared.QmsActionTypeCorrective.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2025-03-15T09:08:32.429Z"),
            URL: unifiedgosdk.Pointer("https://scientific-kiss.biz"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.QmsAction != nil {
        switch res.QmsAction.Mapped.Type {
            case shared.QmsActionMappedTypeMapOfAny:
                // res.QmsAction.Mapped.MapOfAny is populated
            case shared.QmsActionMappedTypeStr:
                // res.QmsAction.Mapped.Str is populated
            case shared.QmsActionMappedTypeNumber:
                // res.QmsAction.Mapped.Number is populated
            case shared.QmsActionMappedTypeBoolean:
                // res.QmsAction.Mapped.Boolean is populated
            case shared.QmsActionMappedTypeArrayOfQmsAction5:
                // res.QmsAction.Mapped.ArrayOfQmsAction5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.PatchQmsActionRequest](../../pkg/models/operations/patchqmsactionrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.PatchQmsActionResponse](../../pkg/models/operations/patchqmsactionresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateQmsAction

Updates the QmsAction identified by `id`. Provide the unified QmsAction fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateQmsAction" method="put" path="/qms/{connection_id}/action/{id}" example="qms_action" -->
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

    res, err := s.Action.UpdateQmsAction(ctx, operations.UpdateQmsActionRequest{
        QmsAction: shared.QmsAction{
            AffectedItems: []shared.QmsAffectedItem{},
            CreatedAt: types.MustNewTimeFromString("2022-03-07T03:01:29.933Z"),
            Description: unifiedgosdk.Pointer("Apparatus aegre ascisco color fugit cunctatio attollo vestrum amaritudo."),
            DueAt: types.MustNewTimeFromString("2022-04-25T11:37:43.155Z"),
            FileIds: []string{},
            ID: unifiedgosdk.Pointer("c2ada24c-fe83-445e-bf09-3d526c8ef6c4"),
            IssueIds: []string{},
            LifecycleState: unifiedgosdk.Pointer("Cancelled"),
            Metadata: []shared.QmsMetadata{},
            Name: unifiedgosdk.Pointer("Add inspection step"),
            Number: unifiedgosdk.Pointer("CAPA-6268"),
            OriginalType: unifiedgosdk.Pointer("Corrective Action"),
            Priority: unifiedgosdk.Pointer("Medium"),
            RootCause: unifiedgosdk.Pointer("Worn tooling"),
            Status: shared.QmsActionStatusCancelled.ToPointer(),
            Type: shared.QmsActionTypeCorrective.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2025-03-15T09:08:32.429Z"),
            URL: unifiedgosdk.Pointer("https://scientific-kiss.biz"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.QmsAction != nil {
        switch res.QmsAction.Mapped.Type {
            case shared.QmsActionMappedTypeMapOfAny:
                // res.QmsAction.Mapped.MapOfAny is populated
            case shared.QmsActionMappedTypeStr:
                // res.QmsAction.Mapped.Str is populated
            case shared.QmsActionMappedTypeNumber:
                // res.QmsAction.Mapped.Number is populated
            case shared.QmsActionMappedTypeBoolean:
                // res.QmsAction.Mapped.Boolean is populated
            case shared.QmsActionMappedTypeArrayOfQmsAction5:
                // res.QmsAction.Mapped.ArrayOfQmsAction5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.UpdateQmsActionRequest](../../pkg/models/operations/updateqmsactionrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.UpdateQmsActionResponse](../../pkg/models/operations/updateqmsactionresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |