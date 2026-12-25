# Channel

## Overview

### Available Operations

* [CreateMessagingChannel](#createmessagingchannel) - Create a channel
* [GetMessagingChannel](#getmessagingchannel) - Retrieve a channel
* [ListMessagingChannels](#listmessagingchannels) - List all channels
* [PatchMessagingChannel](#patchmessagingchannel) - Update a channel
* [RemoveMessagingChannel](#removemessagingchannel) - Remove a channel
* [UpdateMessagingChannel](#updatemessagingchannel) - Update a channel

## CreateMessagingChannel

Creates a MessagingChannel. Provide the unified MessagingChannel fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created MessagingChannel.

### Example Usage

<!-- UsageSnippet language="go" operationID="createMessagingChannel" method="post" path="/messaging/{connection_id}/channel" example="messaging_channel" -->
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

    res, err := s.Channel.CreateMessagingChannel(ctx, operations.CreateMessagingChannelRequest{
        MessagingChannel: shared.MessagingChannel{
            CreatedAt: types.MustNewTimeFromString("2023-10-05T02:09:22.795Z"),
            Description: unifiedgosdk.Pointer("Triduana tenuis."),
            HasSubchannels: unifiedgosdk.Pointer(true),
            ID: unifiedgosdk.Pointer("0aa387b4-8e2a-4e69-874d-ef71b3a35bb8"),
            IsActive: unifiedgosdk.Pointer(false),
            IsPrivate: unifiedgosdk.Pointer(true),
            Members: []shared.MessagingMember{},
            Metadata: []shared.MessagingMetadata{},
            Name: unifiedgosdk.Pointer("tutis"),
            UpdatedAt: types.MustNewTimeFromString("2026-07-16T14:25:57.299Z"),
            WebURL: unifiedgosdk.Pointer("https://blue-intent.biz"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.MessagingChannel != nil {
        switch res.MessagingChannel.Mapped.Type {
            case shared.MessagingChannelMappedTypeMapOfAny:
                // res.MessagingChannel.Mapped.MapOfAny is populated
            case shared.MessagingChannelMappedTypeStr:
                // res.MessagingChannel.Mapped.Str is populated
            case shared.MessagingChannelMappedTypeNumber:
                // res.MessagingChannel.Mapped.Number is populated
            case shared.MessagingChannelMappedTypeBoolean:
                // res.MessagingChannel.Mapped.Boolean is populated
            case shared.MessagingChannelMappedTypeArrayOfMessagingChannel5:
                // res.MessagingChannel.Mapped.ArrayOfMessagingChannel5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.CreateMessagingChannelRequest](../../pkg/models/operations/createmessagingchannelrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.CreateMessagingChannelResponse](../../pkg/models/operations/createmessagingchannelresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetMessagingChannel

Retrieves a single MessagingChannel by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getMessagingChannel" method="get" path="/messaging/{connection_id}/channel/{id}" -->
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

    res, err := s.Channel.GetMessagingChannel(ctx, operations.GetMessagingChannelRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.MessagingChannel != nil {
        switch res.MessagingChannel.Mapped.Type {
            case shared.MessagingChannelMappedTypeMapOfAny:
                // res.MessagingChannel.Mapped.MapOfAny is populated
            case shared.MessagingChannelMappedTypeStr:
                // res.MessagingChannel.Mapped.Str is populated
            case shared.MessagingChannelMappedTypeNumber:
                // res.MessagingChannel.Mapped.Number is populated
            case shared.MessagingChannelMappedTypeBoolean:
                // res.MessagingChannel.Mapped.Boolean is populated
            case shared.MessagingChannelMappedTypeArrayOfMessagingChannel5:
                // res.MessagingChannel.Mapped.ArrayOfMessagingChannel5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.GetMessagingChannelRequest](../../pkg/models/operations/getmessagingchannelrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.GetMessagingChannelResponse](../../pkg/models/operations/getmessagingchannelresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListMessagingChannels

Returns a list of MessagingChannels. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listMessagingChannels" method="get" path="/messaging/{connection_id}/channel" -->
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

    res, err := s.Channel.ListMessagingChannels(ctx, operations.ListMessagingChannelsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.MessagingChannels != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.ListMessagingChannelsRequest](../../pkg/models/operations/listmessagingchannelsrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.ListMessagingChannelsResponse](../../pkg/models/operations/listmessagingchannelsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchMessagingChannel

Updates the MessagingChannel identified by `id`. Provide the unified MessagingChannel fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchMessagingChannel" method="patch" path="/messaging/{connection_id}/channel/{id}" example="messaging_channel" -->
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

    res, err := s.Channel.PatchMessagingChannel(ctx, operations.PatchMessagingChannelRequest{
        MessagingChannel: shared.MessagingChannel{
            CreatedAt: types.MustNewTimeFromString("2023-10-05T02:09:22.795Z"),
            Description: unifiedgosdk.Pointer("Triduana tenuis."),
            HasSubchannels: unifiedgosdk.Pointer(true),
            ID: unifiedgosdk.Pointer("db1ea7b5-eeb5-49e2-bb15-50f132e4181f"),
            IsActive: unifiedgosdk.Pointer(false),
            IsPrivate: unifiedgosdk.Pointer(true),
            Members: []shared.MessagingMember{},
            Metadata: []shared.MessagingMetadata{},
            Name: unifiedgosdk.Pointer("tutis"),
            UpdatedAt: types.MustNewTimeFromString("2026-07-16T14:25:57.304Z"),
            WebURL: unifiedgosdk.Pointer("https://blue-intent.biz"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.MessagingChannel != nil {
        switch res.MessagingChannel.Mapped.Type {
            case shared.MessagingChannelMappedTypeMapOfAny:
                // res.MessagingChannel.Mapped.MapOfAny is populated
            case shared.MessagingChannelMappedTypeStr:
                // res.MessagingChannel.Mapped.Str is populated
            case shared.MessagingChannelMappedTypeNumber:
                // res.MessagingChannel.Mapped.Number is populated
            case shared.MessagingChannelMappedTypeBoolean:
                // res.MessagingChannel.Mapped.Boolean is populated
            case shared.MessagingChannelMappedTypeArrayOfMessagingChannel5:
                // res.MessagingChannel.Mapped.ArrayOfMessagingChannel5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.PatchMessagingChannelRequest](../../pkg/models/operations/patchmessagingchannelrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.PatchMessagingChannelResponse](../../pkg/models/operations/patchmessagingchannelresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveMessagingChannel

Deletes the MessagingChannel identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeMessagingChannel" method="delete" path="/messaging/{connection_id}/channel/{id}" -->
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

    res, err := s.Channel.RemoveMessagingChannel(ctx, operations.RemoveMessagingChannelRequest{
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
| `request`                                                                                                | [operations.RemoveMessagingChannelRequest](../../pkg/models/operations/removemessagingchannelrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.RemoveMessagingChannelResponse](../../pkg/models/operations/removemessagingchannelresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateMessagingChannel

Updates the MessagingChannel identified by `id`. Provide the unified MessagingChannel fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateMessagingChannel" method="put" path="/messaging/{connection_id}/channel/{id}" example="messaging_channel" -->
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

    res, err := s.Channel.UpdateMessagingChannel(ctx, operations.UpdateMessagingChannelRequest{
        MessagingChannel: shared.MessagingChannel{
            CreatedAt: types.MustNewTimeFromString("2023-10-05T02:09:22.795Z"),
            Description: unifiedgosdk.Pointer("Triduana tenuis."),
            HasSubchannels: unifiedgosdk.Pointer(true),
            ID: unifiedgosdk.Pointer("db1ea7b5-eeb5-49e2-bb15-50f132e4181f"),
            IsActive: unifiedgosdk.Pointer(false),
            IsPrivate: unifiedgosdk.Pointer(true),
            Members: []shared.MessagingMember{},
            Metadata: []shared.MessagingMetadata{},
            Name: unifiedgosdk.Pointer("tutis"),
            UpdatedAt: types.MustNewTimeFromString("2026-07-16T14:25:57.304Z"),
            WebURL: unifiedgosdk.Pointer("https://blue-intent.biz"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.MessagingChannel != nil {
        switch res.MessagingChannel.Mapped.Type {
            case shared.MessagingChannelMappedTypeMapOfAny:
                // res.MessagingChannel.Mapped.MapOfAny is populated
            case shared.MessagingChannelMappedTypeStr:
                // res.MessagingChannel.Mapped.Str is populated
            case shared.MessagingChannelMappedTypeNumber:
                // res.MessagingChannel.Mapped.Number is populated
            case shared.MessagingChannelMappedTypeBoolean:
                // res.MessagingChannel.Mapped.Boolean is populated
            case shared.MessagingChannelMappedTypeArrayOfMessagingChannel5:
                // res.MessagingChannel.Mapped.ArrayOfMessagingChannel5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.UpdateMessagingChannelRequest](../../pkg/models/operations/updatemessagingchannelrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.UpdateMessagingChannelResponse](../../pkg/models/operations/updatemessagingchannelresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |