# Call

## Overview

### Available Operations

* [CreateUcCall](#createuccall) - Create a call
* [GetUcCall](#getuccall) - Retrieve a call
* [ListUcCalls](#listuccalls) - List all calls
* [PatchUcCall](#patchuccall) - Update a call
* [UpdateUcCall](#updateuccall) - Update a call

## CreateUcCall

Creates a UcCall. Provide the unified UcCall fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created UcCall.

### Example Usage

<!-- UsageSnippet language="go" operationID="createUcCall" method="post" path="/uc/{connection_id}/call" example="uc_call" -->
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

    res, err := s.Call.CreateUcCall(ctx, operations.CreateUcCallRequest{
        UcCall: shared.UcCall{
            AnswerAt: types.MustNewTimeFromString("2025-06-21T10:06:14.893Z"),
            Contacts: []shared.UcContact{},
            ConversationIdentifier: unifiedgosdk.Pointer("6714f871-d5eb-4ba8-bddc-d9cfd1a51066"),
            CostAmount: unifiedgosdk.Pointer[float64](2.7016),
            CreatedAt: types.MustNewTimeFromString("2023-04-22T19:05:34.882Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            Disposition: unifiedgosdk.Pointer("CALLBACK"),
            DurationSeconds: unifiedgosdk.Pointer[float64](2132.0),
            EndAt: types.MustNewTimeFromString("2024-06-19T20:49:06.013Z"),
            ID: unifiedgosdk.Pointer("6714f871-d5eb-4ba8-bddc-d9cfd1a51066"),
            IsPrivate: unifiedgosdk.Pointer(false),
            Metadata: []shared.UcMetadata{
                shared.UcMetadata{
                    ExtraData: unifiedgosdk.Pointer(shared.CreateUcMetadataExtraDataMapOfAny(
                        map[string]any{

                        },
                    )),
                    Format: shared.UcMetadataFormatText.ToPointer(),
                    ID: unifiedgosdk.Pointer("c73560a3-13aa-4f17-a8fc-8aa9c536cf96"),
                    Namespace: unifiedgosdk.Pointer("custom"),
                    Slug: unifiedgosdk.Pointer("custom_field"),
                    Value: unifiedgosdk.Pointer(shared.CreateUcMetadataValueStr(
                        "curo",
                    )),
                },
            },
            Notes: unifiedgosdk.Pointer("Torrens est arbor audentia laboriosam."),
            QueueIdentifier: unifiedgosdk.Pointer("YvIYeD8s"),
            StartAt: types.MustNewTimeFromString("2023-12-29T17:25:56.043Z"),
            Status: shared.UcCallStatusInProgress.ToPointer(),
            Tags: []string{
                "ratione",
            },
            Telephone: &shared.PropertyUcCallTelephone{
                Telephone: "(507) 787-3877",
                Type: shared.PropertyUcCallTelephoneTypeMobile.ToPointer(),
            },
            Type: shared.UcCallTypeInbound.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2023-08-08T15:32:44.812Z"),
            UserPhone: unifiedgosdk.Pointer("1-894-431-7163 x39343"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.UcCall != nil {
        switch res.UcCall.Mapped.Type {
            case shared.UcCallMappedTypeMapOfAny:
                // res.UcCall.Mapped.MapOfAny is populated
            case shared.UcCallMappedTypeStr:
                // res.UcCall.Mapped.Str is populated
            case shared.UcCallMappedTypeNumber:
                // res.UcCall.Mapped.Number is populated
            case shared.UcCallMappedTypeBoolean:
                // res.UcCall.Mapped.Boolean is populated
            case shared.UcCallMappedTypeArrayOfUcCall5:
                // res.UcCall.Mapped.ArrayOfUcCall5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                            | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `ctx`                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                | :heavy_check_mark:                                                                   | The context to use for the request.                                                  |
| `request`                                                                            | [operations.CreateUcCallRequest](../../pkg/models/operations/createuccallrequest.md) | :heavy_check_mark:                                                                   | The request object to use for the request.                                           |
| `opts`                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                         | :heavy_minus_sign:                                                                   | The options for this request.                                                        |

### Response

**[*operations.CreateUcCallResponse](../../pkg/models/operations/createuccallresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetUcCall

Retrieves a single UcCall by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getUcCall" method="get" path="/uc/{connection_id}/call/{id}" -->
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

    res, err := s.Call.GetUcCall(ctx, operations.GetUcCallRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.UcCall != nil {
        switch res.UcCall.Mapped.Type {
            case shared.UcCallMappedTypeMapOfAny:
                // res.UcCall.Mapped.MapOfAny is populated
            case shared.UcCallMappedTypeStr:
                // res.UcCall.Mapped.Str is populated
            case shared.UcCallMappedTypeNumber:
                // res.UcCall.Mapped.Number is populated
            case shared.UcCallMappedTypeBoolean:
                // res.UcCall.Mapped.Boolean is populated
            case shared.UcCallMappedTypeArrayOfUcCall5:
                // res.UcCall.Mapped.ArrayOfUcCall5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                      | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `ctx`                                                                          | [context.Context](https://pkg.go.dev/context#Context)                          | :heavy_check_mark:                                                             | The context to use for the request.                                            |
| `request`                                                                      | [operations.GetUcCallRequest](../../pkg/models/operations/getuccallrequest.md) | :heavy_check_mark:                                                             | The request object to use for the request.                                     |
| `opts`                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                   | :heavy_minus_sign:                                                             | The options for this request.                                                  |

### Response

**[*operations.GetUcCallResponse](../../pkg/models/operations/getuccallresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListUcCalls

Returns a list of UcCalls. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listUcCalls" method="get" path="/uc/{connection_id}/call" -->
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

    res, err := s.Call.ListUcCalls(ctx, operations.ListUcCallsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.UcCalls != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `ctx`                                                                              | [context.Context](https://pkg.go.dev/context#Context)                              | :heavy_check_mark:                                                                 | The context to use for the request.                                                |
| `request`                                                                          | [operations.ListUcCallsRequest](../../pkg/models/operations/listuccallsrequest.md) | :heavy_check_mark:                                                                 | The request object to use for the request.                                         |
| `opts`                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                       | :heavy_minus_sign:                                                                 | The options for this request.                                                      |

### Response

**[*operations.ListUcCallsResponse](../../pkg/models/operations/listuccallsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchUcCall

Updates the UcCall identified by `id`. Provide the unified UcCall fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchUcCall" method="patch" path="/uc/{connection_id}/call/{id}" example="uc_call" -->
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

    res, err := s.Call.PatchUcCall(ctx, operations.PatchUcCallRequest{
        UcCall: shared.UcCall{
            AnswerAt: types.MustNewTimeFromString("2025-06-21T10:06:14.903Z"),
            Contacts: []shared.UcContact{},
            ConversationIdentifier: unifiedgosdk.Pointer("e3333606-fb24-4022-97dc-248d8036f86e"),
            CostAmount: unifiedgosdk.Pointer[float64](2.7016),
            CreatedAt: types.MustNewTimeFromString("2023-04-22T19:05:34.882Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            Disposition: unifiedgosdk.Pointer("CALLBACK"),
            DurationSeconds: unifiedgosdk.Pointer[float64](2132.0),
            EndAt: types.MustNewTimeFromString("2024-06-19T20:49:06.018Z"),
            ID: unifiedgosdk.Pointer("e3333606-fb24-4022-97dc-248d8036f86e"),
            IsPrivate: unifiedgosdk.Pointer(false),
            Metadata: []shared.UcMetadata{
                shared.UcMetadata{
                    ExtraData: unifiedgosdk.Pointer(shared.CreateUcMetadataExtraDataMapOfAny(
                        map[string]any{

                        },
                    )),
                    Format: shared.UcMetadataFormatText.ToPointer(),
                    ID: unifiedgosdk.Pointer("652a9f81-a2c1-4112-aba3-3dbfa8e4b374"),
                    Namespace: unifiedgosdk.Pointer("custom"),
                    Slug: unifiedgosdk.Pointer("custom_field"),
                    Value: unifiedgosdk.Pointer(shared.CreateUcMetadataValueStr(
                        "curo",
                    )),
                },
            },
            Notes: unifiedgosdk.Pointer("Torrens est arbor audentia laboriosam."),
            QueueIdentifier: unifiedgosdk.Pointer("YvIYeD8s"),
            StartAt: types.MustNewTimeFromString("2023-12-29T17:25:56.046Z"),
            Status: shared.UcCallStatusInProgress.ToPointer(),
            Tags: []string{
                "ratione",
            },
            Telephone: &shared.PropertyUcCallTelephone{
                Telephone: "(507) 787-3877",
                Type: shared.PropertyUcCallTelephoneTypeMobile.ToPointer(),
            },
            Type: shared.UcCallTypeInbound.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2023-08-08T15:32:44.813Z"),
            UserPhone: unifiedgosdk.Pointer("1-894-431-7163 x39343"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.UcCall != nil {
        switch res.UcCall.Mapped.Type {
            case shared.UcCallMappedTypeMapOfAny:
                // res.UcCall.Mapped.MapOfAny is populated
            case shared.UcCallMappedTypeStr:
                // res.UcCall.Mapped.Str is populated
            case shared.UcCallMappedTypeNumber:
                // res.UcCall.Mapped.Number is populated
            case shared.UcCallMappedTypeBoolean:
                // res.UcCall.Mapped.Boolean is populated
            case shared.UcCallMappedTypeArrayOfUcCall5:
                // res.UcCall.Mapped.ArrayOfUcCall5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `ctx`                                                                              | [context.Context](https://pkg.go.dev/context#Context)                              | :heavy_check_mark:                                                                 | The context to use for the request.                                                |
| `request`                                                                          | [operations.PatchUcCallRequest](../../pkg/models/operations/patchuccallrequest.md) | :heavy_check_mark:                                                                 | The request object to use for the request.                                         |
| `opts`                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                       | :heavy_minus_sign:                                                                 | The options for this request.                                                      |

### Response

**[*operations.PatchUcCallResponse](../../pkg/models/operations/patchuccallresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateUcCall

Updates the UcCall identified by `id`. Provide the unified UcCall fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateUcCall" method="put" path="/uc/{connection_id}/call/{id}" example="uc_call" -->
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

    res, err := s.Call.UpdateUcCall(ctx, operations.UpdateUcCallRequest{
        UcCall: shared.UcCall{
            AnswerAt: types.MustNewTimeFromString("2025-06-21T10:06:14.903Z"),
            Contacts: []shared.UcContact{},
            ConversationIdentifier: unifiedgosdk.Pointer("e3333606-fb24-4022-97dc-248d8036f86e"),
            CostAmount: unifiedgosdk.Pointer[float64](2.7016),
            CreatedAt: types.MustNewTimeFromString("2023-04-22T19:05:34.882Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            Disposition: unifiedgosdk.Pointer("CALLBACK"),
            DurationSeconds: unifiedgosdk.Pointer[float64](2132.0),
            EndAt: types.MustNewTimeFromString("2024-06-19T20:49:06.018Z"),
            ID: unifiedgosdk.Pointer("e3333606-fb24-4022-97dc-248d8036f86e"),
            IsPrivate: unifiedgosdk.Pointer(false),
            Metadata: []shared.UcMetadata{
                shared.UcMetadata{
                    ExtraData: unifiedgosdk.Pointer(shared.CreateUcMetadataExtraDataMapOfAny(
                        map[string]any{

                        },
                    )),
                    Format: shared.UcMetadataFormatText.ToPointer(),
                    ID: unifiedgosdk.Pointer("652a9f81-a2c1-4112-aba3-3dbfa8e4b374"),
                    Namespace: unifiedgosdk.Pointer("custom"),
                    Slug: unifiedgosdk.Pointer("custom_field"),
                    Value: unifiedgosdk.Pointer(shared.CreateUcMetadataValueStr(
                        "curo",
                    )),
                },
            },
            Notes: unifiedgosdk.Pointer("Torrens est arbor audentia laboriosam."),
            QueueIdentifier: unifiedgosdk.Pointer("YvIYeD8s"),
            StartAt: types.MustNewTimeFromString("2023-12-29T17:25:56.046Z"),
            Status: shared.UcCallStatusInProgress.ToPointer(),
            Tags: []string{
                "ratione",
            },
            Telephone: &shared.PropertyUcCallTelephone{
                Telephone: "(507) 787-3877",
                Type: shared.PropertyUcCallTelephoneTypeMobile.ToPointer(),
            },
            Type: shared.UcCallTypeInbound.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2023-08-08T15:32:44.813Z"),
            UserPhone: unifiedgosdk.Pointer("1-894-431-7163 x39343"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.UcCall != nil {
        switch res.UcCall.Mapped.Type {
            case shared.UcCallMappedTypeMapOfAny:
                // res.UcCall.Mapped.MapOfAny is populated
            case shared.UcCallMappedTypeStr:
                // res.UcCall.Mapped.Str is populated
            case shared.UcCallMappedTypeNumber:
                // res.UcCall.Mapped.Number is populated
            case shared.UcCallMappedTypeBoolean:
                // res.UcCall.Mapped.Boolean is populated
            case shared.UcCallMappedTypeArrayOfUcCall5:
                // res.UcCall.Mapped.ArrayOfUcCall5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                            | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `ctx`                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                | :heavy_check_mark:                                                                   | The context to use for the request.                                                  |
| `request`                                                                            | [operations.UpdateUcCallRequest](../../pkg/models/operations/updateuccallrequest.md) | :heavy_check_mark:                                                                   | The request object to use for the request.                                           |
| `opts`                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                         | :heavy_minus_sign:                                                                   | The options for this request.                                                        |

### Response

**[*operations.UpdateUcCallResponse](../../pkg/models/operations/updateuccallresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |