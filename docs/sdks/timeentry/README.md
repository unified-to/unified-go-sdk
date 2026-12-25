# Timeentry

## Overview

### Available Operations

* [CreateLegalTimeentry](#createlegaltimeentry) - Create a timeentry
* [GetLegalTimeentry](#getlegaltimeentry) - Retrieve a timeentry
* [ListLegalTimeentries](#listlegaltimeentries) - List all timeentries
* [PatchLegalTimeentry](#patchlegaltimeentry) - Update a timeentry
* [RemoveLegalTimeentry](#removelegaltimeentry) - Remove a timeentry
* [UpdateLegalTimeentry](#updatelegaltimeentry) - Update a timeentry

## CreateLegalTimeentry

Creates a LegalTimeentry. Provide the unified LegalTimeentry fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created LegalTimeentry.

### Example Usage

<!-- UsageSnippet language="go" operationID="createLegalTimeentry" method="post" path="/legal/{connection_id}/timeentry" example="legal_timeentry" -->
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

    res, err := s.Timeentry.CreateLegalTimeentry(ctx, operations.CreateLegalTimeentryRequest{
        LegalTimeentry: shared.LegalTimeentry{
            BillableMinutes: unifiedgosdk.Pointer[float64](390.0),
            CreatedAt: types.MustNewTimeFromString("2022-05-06T03:26:03.756Z"),
            Currency: unifiedgosdk.Pointer("JOD"),
            Description: unifiedgosdk.Pointer("Torrens volaticus comburo."),
            ID: unifiedgosdk.Pointer("9347055a-e94c-4bbc-a169-f8e9003e5b66"),
            IsBillable: unifiedgosdk.Pointer(true),
            Metadata: []shared.LegalMetadata{},
            Minutes: unifiedgosdk.Pointer[float64](390.0),
            RateAmount: unifiedgosdk.Pointer[float64](637.0),
            TotalAmount: unifiedgosdk.Pointer[float64](4140.5),
            UpdatedAt: types.MustNewTimeFromString("2022-07-02T06:22:16.963Z"),
            WorkedAt: types.MustNewTimeFromString("2022-05-06T03:26:03.756Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.LegalTimeentry != nil {
        switch res.LegalTimeentry.Mapped.Type {
            case shared.LegalTimeentryMappedTypeMapOfAny:
                // res.LegalTimeentry.Mapped.MapOfAny is populated
            case shared.LegalTimeentryMappedTypeStr:
                // res.LegalTimeentry.Mapped.Str is populated
            case shared.LegalTimeentryMappedTypeNumber:
                // res.LegalTimeentry.Mapped.Number is populated
            case shared.LegalTimeentryMappedTypeBoolean:
                // res.LegalTimeentry.Mapped.Boolean is populated
            case shared.LegalTimeentryMappedTypeArrayOfLegalTimeentry5:
                // res.LegalTimeentry.Mapped.ArrayOfLegalTimeentry5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.CreateLegalTimeentryRequest](../../pkg/models/operations/createlegaltimeentryrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.CreateLegalTimeentryResponse](../../pkg/models/operations/createlegaltimeentryresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetLegalTimeentry

Retrieves a single LegalTimeentry by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getLegalTimeentry" method="get" path="/legal/{connection_id}/timeentry/{id}" -->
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

    res, err := s.Timeentry.GetLegalTimeentry(ctx, operations.GetLegalTimeentryRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.LegalTimeentry != nil {
        switch res.LegalTimeentry.Mapped.Type {
            case shared.LegalTimeentryMappedTypeMapOfAny:
                // res.LegalTimeentry.Mapped.MapOfAny is populated
            case shared.LegalTimeentryMappedTypeStr:
                // res.LegalTimeentry.Mapped.Str is populated
            case shared.LegalTimeentryMappedTypeNumber:
                // res.LegalTimeentry.Mapped.Number is populated
            case shared.LegalTimeentryMappedTypeBoolean:
                // res.LegalTimeentry.Mapped.Boolean is populated
            case shared.LegalTimeentryMappedTypeArrayOfLegalTimeentry5:
                // res.LegalTimeentry.Mapped.ArrayOfLegalTimeentry5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.GetLegalTimeentryRequest](../../pkg/models/operations/getlegaltimeentryrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.GetLegalTimeentryResponse](../../pkg/models/operations/getlegaltimeentryresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListLegalTimeentries

Returns a list of LegalTimeentries. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listLegalTimeentries" method="get" path="/legal/{connection_id}/timeentry" -->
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

    res, err := s.Timeentry.ListLegalTimeentries(ctx, operations.ListLegalTimeentriesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.LegalTimeentries != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.ListLegalTimeentriesRequest](../../pkg/models/operations/listlegaltimeentriesrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.ListLegalTimeentriesResponse](../../pkg/models/operations/listlegaltimeentriesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchLegalTimeentry

Updates the LegalTimeentry identified by `id`. Provide the unified LegalTimeentry fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchLegalTimeentry" method="patch" path="/legal/{connection_id}/timeentry/{id}" example="legal_timeentry" -->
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

    res, err := s.Timeentry.PatchLegalTimeentry(ctx, operations.PatchLegalTimeentryRequest{
        LegalTimeentry: shared.LegalTimeentry{
            BillableMinutes: unifiedgosdk.Pointer[float64](390.0),
            CreatedAt: types.MustNewTimeFromString("2022-05-06T03:26:03.756Z"),
            Currency: unifiedgosdk.Pointer("JOD"),
            Description: unifiedgosdk.Pointer("Torrens volaticus comburo."),
            ID: unifiedgosdk.Pointer("c09ad45d-2b25-464e-8c1a-f37667963758"),
            IsBillable: unifiedgosdk.Pointer(true),
            Metadata: []shared.LegalMetadata{},
            Minutes: unifiedgosdk.Pointer[float64](390.0),
            RateAmount: unifiedgosdk.Pointer[float64](637.0),
            TotalAmount: unifiedgosdk.Pointer[float64](4140.5),
            UpdatedAt: types.MustNewTimeFromString("2022-07-02T06:22:16.963Z"),
            WorkedAt: types.MustNewTimeFromString("2022-05-06T03:26:03.756Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.LegalTimeentry != nil {
        switch res.LegalTimeentry.Mapped.Type {
            case shared.LegalTimeentryMappedTypeMapOfAny:
                // res.LegalTimeentry.Mapped.MapOfAny is populated
            case shared.LegalTimeentryMappedTypeStr:
                // res.LegalTimeentry.Mapped.Str is populated
            case shared.LegalTimeentryMappedTypeNumber:
                // res.LegalTimeentry.Mapped.Number is populated
            case shared.LegalTimeentryMappedTypeBoolean:
                // res.LegalTimeentry.Mapped.Boolean is populated
            case shared.LegalTimeentryMappedTypeArrayOfLegalTimeentry5:
                // res.LegalTimeentry.Mapped.ArrayOfLegalTimeentry5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.PatchLegalTimeentryRequest](../../pkg/models/operations/patchlegaltimeentryrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.PatchLegalTimeentryResponse](../../pkg/models/operations/patchlegaltimeentryresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveLegalTimeentry

Deletes the LegalTimeentry identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeLegalTimeentry" method="delete" path="/legal/{connection_id}/timeentry/{id}" -->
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

    res, err := s.Timeentry.RemoveLegalTimeentry(ctx, operations.RemoveLegalTimeentryRequest{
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
| `request`                                                                                            | [operations.RemoveLegalTimeentryRequest](../../pkg/models/operations/removelegaltimeentryrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.RemoveLegalTimeentryResponse](../../pkg/models/operations/removelegaltimeentryresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateLegalTimeentry

Updates the LegalTimeentry identified by `id`. Provide the unified LegalTimeentry fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateLegalTimeentry" method="put" path="/legal/{connection_id}/timeentry/{id}" example="legal_timeentry" -->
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

    res, err := s.Timeentry.UpdateLegalTimeentry(ctx, operations.UpdateLegalTimeentryRequest{
        LegalTimeentry: shared.LegalTimeentry{
            BillableMinutes: unifiedgosdk.Pointer[float64](390.0),
            CreatedAt: types.MustNewTimeFromString("2022-05-06T03:26:03.756Z"),
            Currency: unifiedgosdk.Pointer("JOD"),
            Description: unifiedgosdk.Pointer("Torrens volaticus comburo."),
            ID: unifiedgosdk.Pointer("c09ad45d-2b25-464e-8c1a-f37667963758"),
            IsBillable: unifiedgosdk.Pointer(true),
            Metadata: []shared.LegalMetadata{},
            Minutes: unifiedgosdk.Pointer[float64](390.0),
            RateAmount: unifiedgosdk.Pointer[float64](637.0),
            TotalAmount: unifiedgosdk.Pointer[float64](4140.5),
            UpdatedAt: types.MustNewTimeFromString("2022-07-02T06:22:16.963Z"),
            WorkedAt: types.MustNewTimeFromString("2022-05-06T03:26:03.756Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.LegalTimeentry != nil {
        switch res.LegalTimeentry.Mapped.Type {
            case shared.LegalTimeentryMappedTypeMapOfAny:
                // res.LegalTimeentry.Mapped.MapOfAny is populated
            case shared.LegalTimeentryMappedTypeStr:
                // res.LegalTimeentry.Mapped.Str is populated
            case shared.LegalTimeentryMappedTypeNumber:
                // res.LegalTimeentry.Mapped.Number is populated
            case shared.LegalTimeentryMappedTypeBoolean:
                // res.LegalTimeentry.Mapped.Boolean is populated
            case shared.LegalTimeentryMappedTypeArrayOfLegalTimeentry5:
                // res.LegalTimeentry.Mapped.ArrayOfLegalTimeentry5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.UpdateLegalTimeentryRequest](../../pkg/models/operations/updatelegaltimeentryrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.UpdateLegalTimeentryResponse](../../pkg/models/operations/updatelegaltimeentryresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |