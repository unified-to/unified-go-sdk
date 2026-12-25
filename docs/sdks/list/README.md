# List

## Overview

### Available Operations

* [CreateMartechList](#createmartechlist) - Create a list
* [GetMartechList](#getmartechlist) - Retrieve a list
* [ListMartechLists](#listmartechlists) - List all lists
* [PatchMartechList](#patchmartechlist) - Update a list
* [RemoveMartechList](#removemartechlist) - Remove a list
* [UpdateMartechList](#updatemartechlist) - Update a list

## CreateMartechList

Creates a MarketingList. Provide the unified MarketingList fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created MarketingList.

### Example Usage

<!-- UsageSnippet language="go" operationID="createMartechList" method="post" path="/martech/{connection_id}/list" example="martech_list" -->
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

    res, err := s.List.CreateMartechList(ctx, operations.CreateMartechListRequest{
        MarketingList: shared.MarketingList{
            Address: &shared.PropertyMarketingListAddress{
                Address1: unifiedgosdk.Pointer("33559 Darian Center"),
                Address2: unifiedgosdk.Pointer("Suite 796"),
                City: unifiedgosdk.Pointer("East Braulio"),
                Country: unifiedgosdk.Pointer("Liechtenstein"),
                PostalCode: unifiedgosdk.Pointer("65647-1692"),
                Region: unifiedgosdk.Pointer("AZ"),
            },
            CreatedAt: types.MustNewTimeFromString("2019-09-18T02:01:36.950Z"),
            Description: unifiedgosdk.Pointer("Adamo currus at tutamen cubo."),
            ID: unifiedgosdk.Pointer("91f364ed-bfed-40c4-90c5-e9696c9b2494"),
            IsActive: unifiedgosdk.Pointer(true),
            Language: unifiedgosdk.Pointer("pl"),
            Metadata: []shared.MarketingMetadata{},
            Name: unifiedgosdk.Pointer("Kids Newsletter"),
            SenderCompany: unifiedgosdk.Pointer("Monahan, Kerluke and Grant"),
            SenderEmail: unifiedgosdk.Pointer("kaci.weissnat@hotmail.com"),
            SenderName: unifiedgosdk.Pointer("Kaci Weissnat"),
            SenderPhone: unifiedgosdk.Pointer("595.823.3882 x724"),
            Subject: unifiedgosdk.Pointer("Celo calco contra asporto vallum solutio deficio paens demergo."),
            UpdatedAt: types.MustNewTimeFromString("2022-10-10T18:42:15.832Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.MarketingList != nil {
        switch res.MarketingList.Mapped.Type {
            case shared.MarketingListMappedTypeMapOfAny:
                // res.MarketingList.Mapped.MapOfAny is populated
            case shared.MarketingListMappedTypeStr:
                // res.MarketingList.Mapped.Str is populated
            case shared.MarketingListMappedTypeNumber:
                // res.MarketingList.Mapped.Number is populated
            case shared.MarketingListMappedTypeBoolean:
                // res.MarketingList.Mapped.Boolean is populated
            case shared.MarketingListMappedTypeArrayOfMarketingList5:
                // res.MarketingList.Mapped.ArrayOfMarketingList5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.CreateMartechListRequest](../../pkg/models/operations/createmartechlistrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.CreateMartechListResponse](../../pkg/models/operations/createmartechlistresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetMartechList

Retrieves a single MarketingList by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getMartechList" method="get" path="/martech/{connection_id}/list/{id}" -->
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

    res, err := s.List.GetMartechList(ctx, operations.GetMartechListRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.MarketingList != nil {
        switch res.MarketingList.Mapped.Type {
            case shared.MarketingListMappedTypeMapOfAny:
                // res.MarketingList.Mapped.MapOfAny is populated
            case shared.MarketingListMappedTypeStr:
                // res.MarketingList.Mapped.Str is populated
            case shared.MarketingListMappedTypeNumber:
                // res.MarketingList.Mapped.Number is populated
            case shared.MarketingListMappedTypeBoolean:
                // res.MarketingList.Mapped.Boolean is populated
            case shared.MarketingListMappedTypeArrayOfMarketingList5:
                // res.MarketingList.Mapped.ArrayOfMarketingList5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.GetMartechListRequest](../../pkg/models/operations/getmartechlistrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.GetMartechListResponse](../../pkg/models/operations/getmartechlistresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListMartechLists

Returns a list of MarketingLists. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listMartechLists" method="get" path="/martech/{connection_id}/list" -->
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

    res, err := s.List.ListMartechLists(ctx, operations.ListMartechListsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.MarketingLists != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.ListMartechListsRequest](../../pkg/models/operations/listmartechlistsrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.ListMartechListsResponse](../../pkg/models/operations/listmartechlistsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchMartechList

Updates the MarketingList identified by `id`. Provide the unified MarketingList fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchMartechList" method="patch" path="/martech/{connection_id}/list/{id}" example="martech_list" -->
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

    res, err := s.List.PatchMartechList(ctx, operations.PatchMartechListRequest{
        MarketingList: shared.MarketingList{
            Address: &shared.PropertyMarketingListAddress{
                Address1: unifiedgosdk.Pointer("33559 Darian Center"),
                Address2: unifiedgosdk.Pointer("Suite 796"),
                City: unifiedgosdk.Pointer("East Braulio"),
                Country: unifiedgosdk.Pointer("Liechtenstein"),
                PostalCode: unifiedgosdk.Pointer("65647-1692"),
                Region: unifiedgosdk.Pointer("AZ"),
            },
            CreatedAt: types.MustNewTimeFromString("2019-09-18T02:01:36.950Z"),
            Description: unifiedgosdk.Pointer("Adamo currus at tutamen cubo."),
            ID: unifiedgosdk.Pointer("0e397313-6229-40df-820c-c5b2dcf478a9"),
            IsActive: unifiedgosdk.Pointer(true),
            Language: unifiedgosdk.Pointer("pl"),
            Metadata: []shared.MarketingMetadata{},
            Name: unifiedgosdk.Pointer("Kids Newsletter"),
            SenderCompany: unifiedgosdk.Pointer("Monahan, Kerluke and Grant"),
            SenderEmail: unifiedgosdk.Pointer("kaci.weissnat@hotmail.com"),
            SenderName: unifiedgosdk.Pointer("Kaci Weissnat"),
            SenderPhone: unifiedgosdk.Pointer("595.823.3882 x724"),
            Subject: unifiedgosdk.Pointer("Celo calco contra asporto vallum solutio deficio paens demergo."),
            UpdatedAt: types.MustNewTimeFromString("2022-10-10T18:42:15.837Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.MarketingList != nil {
        switch res.MarketingList.Mapped.Type {
            case shared.MarketingListMappedTypeMapOfAny:
                // res.MarketingList.Mapped.MapOfAny is populated
            case shared.MarketingListMappedTypeStr:
                // res.MarketingList.Mapped.Str is populated
            case shared.MarketingListMappedTypeNumber:
                // res.MarketingList.Mapped.Number is populated
            case shared.MarketingListMappedTypeBoolean:
                // res.MarketingList.Mapped.Boolean is populated
            case shared.MarketingListMappedTypeArrayOfMarketingList5:
                // res.MarketingList.Mapped.ArrayOfMarketingList5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.PatchMartechListRequest](../../pkg/models/operations/patchmartechlistrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.PatchMartechListResponse](../../pkg/models/operations/patchmartechlistresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveMartechList

Deletes the MarketingList identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeMartechList" method="delete" path="/martech/{connection_id}/list/{id}" -->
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

    res, err := s.List.RemoveMartechList(ctx, operations.RemoveMartechListRequest{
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

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.RemoveMartechListRequest](../../pkg/models/operations/removemartechlistrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.RemoveMartechListResponse](../../pkg/models/operations/removemartechlistresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateMartechList

Updates the MarketingList identified by `id`. Provide the unified MarketingList fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateMartechList" method="put" path="/martech/{connection_id}/list/{id}" example="martech_list" -->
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

    res, err := s.List.UpdateMartechList(ctx, operations.UpdateMartechListRequest{
        MarketingList: shared.MarketingList{
            Address: &shared.PropertyMarketingListAddress{
                Address1: unifiedgosdk.Pointer("33559 Darian Center"),
                Address2: unifiedgosdk.Pointer("Suite 796"),
                City: unifiedgosdk.Pointer("East Braulio"),
                Country: unifiedgosdk.Pointer("Liechtenstein"),
                PostalCode: unifiedgosdk.Pointer("65647-1692"),
                Region: unifiedgosdk.Pointer("AZ"),
            },
            CreatedAt: types.MustNewTimeFromString("2019-09-18T02:01:36.950Z"),
            Description: unifiedgosdk.Pointer("Adamo currus at tutamen cubo."),
            ID: unifiedgosdk.Pointer("0e397313-6229-40df-820c-c5b2dcf478a9"),
            IsActive: unifiedgosdk.Pointer(true),
            Language: unifiedgosdk.Pointer("pl"),
            Metadata: []shared.MarketingMetadata{},
            Name: unifiedgosdk.Pointer("Kids Newsletter"),
            SenderCompany: unifiedgosdk.Pointer("Monahan, Kerluke and Grant"),
            SenderEmail: unifiedgosdk.Pointer("kaci.weissnat@hotmail.com"),
            SenderName: unifiedgosdk.Pointer("Kaci Weissnat"),
            SenderPhone: unifiedgosdk.Pointer("595.823.3882 x724"),
            Subject: unifiedgosdk.Pointer("Celo calco contra asporto vallum solutio deficio paens demergo."),
            UpdatedAt: types.MustNewTimeFromString("2022-10-10T18:42:15.837Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.MarketingList != nil {
        switch res.MarketingList.Mapped.Type {
            case shared.MarketingListMappedTypeMapOfAny:
                // res.MarketingList.Mapped.MapOfAny is populated
            case shared.MarketingListMappedTypeStr:
                // res.MarketingList.Mapped.Str is populated
            case shared.MarketingListMappedTypeNumber:
                // res.MarketingList.Mapped.Number is populated
            case shared.MarketingListMappedTypeBoolean:
                // res.MarketingList.Mapped.Boolean is populated
            case shared.MarketingListMappedTypeArrayOfMarketingList5:
                // res.MarketingList.Mapped.ArrayOfMarketingList5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.UpdateMartechListRequest](../../pkg/models/operations/updatemartechlistrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.UpdateMartechListResponse](../../pkg/models/operations/updatemartechlistresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |