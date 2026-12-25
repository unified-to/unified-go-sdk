# Segment

## Overview

### Available Operations

* [CreateCdpSegment](#createcdpsegment) - Create a segment
* [GetCdpSegment](#getcdpsegment) - Retrieve a segment
* [ListCdpSegments](#listcdpsegments) - List all segments
* [PatchCdpSegment](#patchcdpsegment) - Update a segment
* [RemoveCdpSegment](#removecdpsegment) - Remove a segment
* [UpdateCdpSegment](#updatecdpsegment) - Update a segment

## CreateCdpSegment

Creates a CdpSegment. Provide the unified CdpSegment fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created CdpSegment.

### Example Usage

<!-- UsageSnippet language="go" operationID="createCdpSegment" method="post" path="/cdp/{connection_id}/segment" -->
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

    res, err := s.Segment.CreateCdpSegment(ctx, operations.CreateCdpSegmentRequest{
        CdpSegment: shared.CdpSegment{},
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpSegment != nil {
        switch res.CdpSegment.Mapped.Type {
            case shared.CdpSegmentMappedTypeMapOfAny:
                // res.CdpSegment.Mapped.MapOfAny is populated
            case shared.CdpSegmentMappedTypeStr:
                // res.CdpSegment.Mapped.Str is populated
            case shared.CdpSegmentMappedTypeNumber:
                // res.CdpSegment.Mapped.Number is populated
            case shared.CdpSegmentMappedTypeBoolean:
                // res.CdpSegment.Mapped.Boolean is populated
            case shared.CdpSegmentMappedTypeArrayOfCdpSegment5:
                // res.CdpSegment.Mapped.ArrayOfCdpSegment5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.CreateCdpSegmentRequest](../../pkg/models/operations/createcdpsegmentrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.CreateCdpSegmentResponse](../../pkg/models/operations/createcdpsegmentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetCdpSegment

Retrieves a single CdpSegment by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getCdpSegment" method="get" path="/cdp/{connection_id}/segment/{id}" -->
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

    res, err := s.Segment.GetCdpSegment(ctx, operations.GetCdpSegmentRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpSegment != nil {
        switch res.CdpSegment.Mapped.Type {
            case shared.CdpSegmentMappedTypeMapOfAny:
                // res.CdpSegment.Mapped.MapOfAny is populated
            case shared.CdpSegmentMappedTypeStr:
                // res.CdpSegment.Mapped.Str is populated
            case shared.CdpSegmentMappedTypeNumber:
                // res.CdpSegment.Mapped.Number is populated
            case shared.CdpSegmentMappedTypeBoolean:
                // res.CdpSegment.Mapped.Boolean is populated
            case shared.CdpSegmentMappedTypeArrayOfCdpSegment5:
                // res.CdpSegment.Mapped.ArrayOfCdpSegment5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `ctx`                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                  | :heavy_check_mark:                                                                     | The context to use for the request.                                                    |
| `request`                                                                              | [operations.GetCdpSegmentRequest](../../pkg/models/operations/getcdpsegmentrequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `opts`                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                           | :heavy_minus_sign:                                                                     | The options for this request.                                                          |

### Response

**[*operations.GetCdpSegmentResponse](../../pkg/models/operations/getcdpsegmentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListCdpSegments

Returns a list of CdpSegments. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listCdpSegments" method="get" path="/cdp/{connection_id}/segment" -->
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

    res, err := s.Segment.ListCdpSegments(ctx, operations.ListCdpSegmentsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpSegments != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.ListCdpSegmentsRequest](../../pkg/models/operations/listcdpsegmentsrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.ListCdpSegmentsResponse](../../pkg/models/operations/listcdpsegmentsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchCdpSegment

Updates the CdpSegment identified by `id`. Provide the unified CdpSegment fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchCdpSegment" method="patch" path="/cdp/{connection_id}/segment/{id}" -->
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

    res, err := s.Segment.PatchCdpSegment(ctx, operations.PatchCdpSegmentRequest{
        CdpSegment: shared.CdpSegment{},
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpSegment != nil {
        switch res.CdpSegment.Mapped.Type {
            case shared.CdpSegmentMappedTypeMapOfAny:
                // res.CdpSegment.Mapped.MapOfAny is populated
            case shared.CdpSegmentMappedTypeStr:
                // res.CdpSegment.Mapped.Str is populated
            case shared.CdpSegmentMappedTypeNumber:
                // res.CdpSegment.Mapped.Number is populated
            case shared.CdpSegmentMappedTypeBoolean:
                // res.CdpSegment.Mapped.Boolean is populated
            case shared.CdpSegmentMappedTypeArrayOfCdpSegment5:
                // res.CdpSegment.Mapped.ArrayOfCdpSegment5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.PatchCdpSegmentRequest](../../pkg/models/operations/patchcdpsegmentrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.PatchCdpSegmentResponse](../../pkg/models/operations/patchcdpsegmentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveCdpSegment

Deletes the CdpSegment identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeCdpSegment" method="delete" path="/cdp/{connection_id}/segment/{id}" -->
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

    res, err := s.Segment.RemoveCdpSegment(ctx, operations.RemoveCdpSegmentRequest{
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
| `request`                                                                                    | [operations.RemoveCdpSegmentRequest](../../pkg/models/operations/removecdpsegmentrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.RemoveCdpSegmentResponse](../../pkg/models/operations/removecdpsegmentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateCdpSegment

Updates the CdpSegment identified by `id`. Provide the unified CdpSegment fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateCdpSegment" method="put" path="/cdp/{connection_id}/segment/{id}" -->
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

    res, err := s.Segment.UpdateCdpSegment(ctx, operations.UpdateCdpSegmentRequest{
        CdpSegment: shared.CdpSegment{},
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpSegment != nil {
        switch res.CdpSegment.Mapped.Type {
            case shared.CdpSegmentMappedTypeMapOfAny:
                // res.CdpSegment.Mapped.MapOfAny is populated
            case shared.CdpSegmentMappedTypeStr:
                // res.CdpSegment.Mapped.Str is populated
            case shared.CdpSegmentMappedTypeNumber:
                // res.CdpSegment.Mapped.Number is populated
            case shared.CdpSegmentMappedTypeBoolean:
                // res.CdpSegment.Mapped.Boolean is populated
            case shared.CdpSegmentMappedTypeArrayOfCdpSegment5:
                // res.CdpSegment.Mapped.ArrayOfCdpSegment5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.UpdateCdpSegmentRequest](../../pkg/models/operations/updatecdpsegmentrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.UpdateCdpSegmentResponse](../../pkg/models/operations/updatecdpsegmentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |