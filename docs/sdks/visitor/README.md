# Visitor

## Overview

### Available Operations

* [CreateAnalyticsVisitor](#createanalyticsvisitor) - Create a visitor
* [GetAnalyticsVisitor](#getanalyticsvisitor) - Retrieve a visitor
* [ListAnalyticsVisitors](#listanalyticsvisitors) - List all visitors
* [PatchAnalyticsVisitor](#patchanalyticsvisitor) - Update a visitor
* [RemoveAnalyticsVisitor](#removeanalyticsvisitor) - Remove a visitor
* [UpdateAnalyticsVisitor](#updateanalyticsvisitor) - Update a visitor

## CreateAnalyticsVisitor

Creates a AnalyticsVisitor. Provide the unified AnalyticsVisitor fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AnalyticsVisitor.

### Example Usage

<!-- UsageSnippet language="go" operationID="createAnalyticsVisitor" method="post" path="/analytics/{connection_id}/visitor" example="analytics_visitor" -->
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

    res, err := s.Visitor.CreateAnalyticsVisitor(ctx, operations.CreateAnalyticsVisitorRequest{
        AnalyticsVisitor: shared.AnalyticsVisitor{
            CreatedAt: types.MustNewTimeFromString("2020-04-16T20:29:48.281Z"),
            Email: unifiedgosdk.Pointer("madisen.jenkins@icloud.com"),
            FirstSeenAt: types.MustNewTimeFromString("2020-04-16T20:29:48.281Z"),
            ID: unifiedgosdk.Pointer("057a25b6-becc-41ce-a6b4-1111517cfb57"),
            LastSeenAt: types.MustNewTimeFromString("2025-02-28T06:02:33.942Z"),
            Metadata: map[string]shared.PropertyAnalyticsVisitorMetadata{
                "segment": shared.PropertyAnalyticsVisitorMetadata{},
            },
            TotalEvents: unifiedgosdk.Pointer[float64](2916.0),
            UpdatedAt: types.MustNewTimeFromString("2025-08-21T08:23:21.227Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AnalyticsVisitor != nil {
        switch res.AnalyticsVisitor.Mapped.Type {
            case shared.AnalyticsVisitorMappedTypeMapOfAny:
                // res.AnalyticsVisitor.Mapped.MapOfAny is populated
            case shared.AnalyticsVisitorMappedTypeStr:
                // res.AnalyticsVisitor.Mapped.Str is populated
            case shared.AnalyticsVisitorMappedTypeNumber:
                // res.AnalyticsVisitor.Mapped.Number is populated
            case shared.AnalyticsVisitorMappedTypeBoolean:
                // res.AnalyticsVisitor.Mapped.Boolean is populated
            case shared.AnalyticsVisitorMappedTypeArrayOfAnalyticsVisitor5:
                // res.AnalyticsVisitor.Mapped.ArrayOfAnalyticsVisitor5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.CreateAnalyticsVisitorRequest](../../pkg/models/operations/createanalyticsvisitorrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.CreateAnalyticsVisitorResponse](../../pkg/models/operations/createanalyticsvisitorresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetAnalyticsVisitor

Retrieves a single AnalyticsVisitor by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getAnalyticsVisitor" method="get" path="/analytics/{connection_id}/visitor/{id}" -->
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

    res, err := s.Visitor.GetAnalyticsVisitor(ctx, operations.GetAnalyticsVisitorRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AnalyticsVisitor != nil {
        switch res.AnalyticsVisitor.Mapped.Type {
            case shared.AnalyticsVisitorMappedTypeMapOfAny:
                // res.AnalyticsVisitor.Mapped.MapOfAny is populated
            case shared.AnalyticsVisitorMappedTypeStr:
                // res.AnalyticsVisitor.Mapped.Str is populated
            case shared.AnalyticsVisitorMappedTypeNumber:
                // res.AnalyticsVisitor.Mapped.Number is populated
            case shared.AnalyticsVisitorMappedTypeBoolean:
                // res.AnalyticsVisitor.Mapped.Boolean is populated
            case shared.AnalyticsVisitorMappedTypeArrayOfAnalyticsVisitor5:
                // res.AnalyticsVisitor.Mapped.ArrayOfAnalyticsVisitor5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.GetAnalyticsVisitorRequest](../../pkg/models/operations/getanalyticsvisitorrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.GetAnalyticsVisitorResponse](../../pkg/models/operations/getanalyticsvisitorresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListAnalyticsVisitors

Returns a list of AnalyticsVisitors. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listAnalyticsVisitors" method="get" path="/analytics/{connection_id}/visitor" -->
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

    res, err := s.Visitor.ListAnalyticsVisitors(ctx, operations.ListAnalyticsVisitorsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AnalyticsVisitors != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.ListAnalyticsVisitorsRequest](../../pkg/models/operations/listanalyticsvisitorsrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.ListAnalyticsVisitorsResponse](../../pkg/models/operations/listanalyticsvisitorsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchAnalyticsVisitor

Updates the AnalyticsVisitor identified by `id`. Provide the unified AnalyticsVisitor fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchAnalyticsVisitor" method="patch" path="/analytics/{connection_id}/visitor/{id}" example="analytics_visitor" -->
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

    res, err := s.Visitor.PatchAnalyticsVisitor(ctx, operations.PatchAnalyticsVisitorRequest{
        AnalyticsVisitor: shared.AnalyticsVisitor{
            CreatedAt: types.MustNewTimeFromString("2020-04-16T20:29:48.281Z"),
            Email: unifiedgosdk.Pointer("madisen.jenkins@icloud.com"),
            FirstSeenAt: types.MustNewTimeFromString("2020-04-16T20:29:48.281Z"),
            ID: unifiedgosdk.Pointer("8f26906f-0360-4e5e-ba18-adc119d04db5"),
            LastSeenAt: types.MustNewTimeFromString("2025-02-28T06:02:33.948Z"),
            Metadata: map[string]shared.PropertyAnalyticsVisitorMetadata{
                "segment": shared.PropertyAnalyticsVisitorMetadata{},
            },
            TotalEvents: unifiedgosdk.Pointer[float64](2916.0),
            UpdatedAt: types.MustNewTimeFromString("2025-08-21T08:23:21.232Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AnalyticsVisitor != nil {
        switch res.AnalyticsVisitor.Mapped.Type {
            case shared.AnalyticsVisitorMappedTypeMapOfAny:
                // res.AnalyticsVisitor.Mapped.MapOfAny is populated
            case shared.AnalyticsVisitorMappedTypeStr:
                // res.AnalyticsVisitor.Mapped.Str is populated
            case shared.AnalyticsVisitorMappedTypeNumber:
                // res.AnalyticsVisitor.Mapped.Number is populated
            case shared.AnalyticsVisitorMappedTypeBoolean:
                // res.AnalyticsVisitor.Mapped.Boolean is populated
            case shared.AnalyticsVisitorMappedTypeArrayOfAnalyticsVisitor5:
                // res.AnalyticsVisitor.Mapped.ArrayOfAnalyticsVisitor5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.PatchAnalyticsVisitorRequest](../../pkg/models/operations/patchanalyticsvisitorrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.PatchAnalyticsVisitorResponse](../../pkg/models/operations/patchanalyticsvisitorresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveAnalyticsVisitor

Deletes the AnalyticsVisitor identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeAnalyticsVisitor" method="delete" path="/analytics/{connection_id}/visitor/{id}" -->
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

    res, err := s.Visitor.RemoveAnalyticsVisitor(ctx, operations.RemoveAnalyticsVisitorRequest{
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
| `request`                                                                                                | [operations.RemoveAnalyticsVisitorRequest](../../pkg/models/operations/removeanalyticsvisitorrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.RemoveAnalyticsVisitorResponse](../../pkg/models/operations/removeanalyticsvisitorresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateAnalyticsVisitor

Updates the AnalyticsVisitor identified by `id`. Provide the unified AnalyticsVisitor fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateAnalyticsVisitor" method="put" path="/analytics/{connection_id}/visitor/{id}" example="analytics_visitor" -->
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

    res, err := s.Visitor.UpdateAnalyticsVisitor(ctx, operations.UpdateAnalyticsVisitorRequest{
        AnalyticsVisitor: shared.AnalyticsVisitor{
            CreatedAt: types.MustNewTimeFromString("2020-04-16T20:29:48.281Z"),
            Email: unifiedgosdk.Pointer("madisen.jenkins@icloud.com"),
            FirstSeenAt: types.MustNewTimeFromString("2020-04-16T20:29:48.281Z"),
            ID: unifiedgosdk.Pointer("8f26906f-0360-4e5e-ba18-adc119d04db5"),
            LastSeenAt: types.MustNewTimeFromString("2025-02-28T06:02:33.948Z"),
            Metadata: map[string]shared.PropertyAnalyticsVisitorMetadata{
                "segment": shared.PropertyAnalyticsVisitorMetadata{},
            },
            TotalEvents: unifiedgosdk.Pointer[float64](2916.0),
            UpdatedAt: types.MustNewTimeFromString("2025-08-21T08:23:21.232Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AnalyticsVisitor != nil {
        switch res.AnalyticsVisitor.Mapped.Type {
            case shared.AnalyticsVisitorMappedTypeMapOfAny:
                // res.AnalyticsVisitor.Mapped.MapOfAny is populated
            case shared.AnalyticsVisitorMappedTypeStr:
                // res.AnalyticsVisitor.Mapped.Str is populated
            case shared.AnalyticsVisitorMappedTypeNumber:
                // res.AnalyticsVisitor.Mapped.Number is populated
            case shared.AnalyticsVisitorMappedTypeBoolean:
                // res.AnalyticsVisitor.Mapped.Boolean is populated
            case shared.AnalyticsVisitorMappedTypeArrayOfAnalyticsVisitor5:
                // res.AnalyticsVisitor.Mapped.ArrayOfAnalyticsVisitor5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.UpdateAnalyticsVisitorRequest](../../pkg/models/operations/updateanalyticsvisitorrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.UpdateAnalyticsVisitorResponse](../../pkg/models/operations/updateanalyticsvisitorresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |