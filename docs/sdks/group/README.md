# Group

## Overview

### Available Operations

* [CreateAdsGroup](#createadsgroup) - Create a group
* [CreateHrisGroup](#createhrisgroup) - Create a group
* [CreateScimGroups](#createscimgroups) - Create group
* [GetAdsGroup](#getadsgroup) - Retrieve a group
* [GetClubsGroup](#getclubsgroup) - Retrieve a group
* [GetHrisGroup](#gethrisgroup) - Retrieve a group
* [GetScimGroups](#getscimgroups) - Get group
* [ListAdsGroups](#listadsgroups) - List all groups
* [ListClubsGroups](#listclubsgroups) - List all groups
* [ListHrisGroups](#listhrisgroups) - List all groups
* [ListScimGroups](#listscimgroups) - List groups
* [PatchAdsGroup](#patchadsgroup) - Update a group
* [PatchHrisGroup](#patchhrisgroup) - Update a group
* [PatchScimGroups](#patchscimgroups) - Update group
* [RemoveAdsGroup](#removeadsgroup) - Remove a group
* [RemoveHrisGroup](#removehrisgroup) - Remove a group
* [RemoveScimGroups](#removescimgroups) - Delete group
* [UpdateAdsGroup](#updateadsgroup) - Update a group
* [UpdateHrisGroup](#updatehrisgroup) - Update a group
* [UpdateScimGroups](#updatescimgroups) - Update group

## CreateAdsGroup

Creates a AdsGroup. Provide the unified AdsGroup fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsGroup.

### Example Usage

<!-- UsageSnippet language="go" operationID="createAdsGroup" method="post" path="/ads/{connection_id}/group" example="ads_group" -->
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

    res, err := s.Group.CreateAdsGroup(ctx, operations.CreateAdsGroupRequest{
        AdsGroup: shared.AdsGroup{
            BeneficiaryName: unifiedgosdk.Pointer("Wiza, Pollich-Wiegand and Frami"),
            BidAmount: unifiedgosdk.Pointer[float64](26.16030164062977),
            BudgetAmount: unifiedgosdk.Pointer[float64](5099.175239447504),
            BudgetPeriod: shared.AdsGroupBudgetPeriodMonthly.ToPointer(),
            CreatedAt: types.MustNewTimeFromString("2019-08-29T17:59:41.045Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            EffectiveStatus: shared.AdsGroupEffectiveStatusPaused.ToPointer(),
            EndAt: types.MustNewTimeFromString("2026-08-26T23:14:48.466Z"),
            FinalURL: unifiedgosdk.Pointer("https://extra-large-fort.info"),
            ID: unifiedgosdk.Pointer("881e3ebf-a36a-4270-ba56-640b661fbac1"),
            LanguageLocale: unifiedgosdk.Pointer("fr-FR"),
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Shanahan, Schumm and Emard"),
            StartAt: types.MustNewTimeFromString("2026-03-08T23:25:14.146Z"),
            Status: shared.AdsGroupStatusProcessing.ToPointer(),
            Targeting: &shared.PropertyAdsGroupTargeting{},
            UpdatedAt: types.MustNewTimeFromString("2022-02-04T14:10:19.690Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsGroup != nil {
        switch res.AdsGroup.Mapped.Type {
            case shared.AdsGroupMappedTypeMapOfAny:
                // res.AdsGroup.Mapped.MapOfAny is populated
            case shared.AdsGroupMappedTypeStr:
                // res.AdsGroup.Mapped.Str is populated
            case shared.AdsGroupMappedTypeNumber:
                // res.AdsGroup.Mapped.Number is populated
            case shared.AdsGroupMappedTypeBoolean:
                // res.AdsGroup.Mapped.Boolean is populated
            case shared.AdsGroupMappedTypeArrayOfAdsGroup5:
                // res.AdsGroup.Mapped.ArrayOfAdsGroup5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.CreateAdsGroupRequest](../../pkg/models/operations/createadsgrouprequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.CreateAdsGroupResponse](../../pkg/models/operations/createadsgroupresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreateHrisGroup

Creates a HrisGroup. Provide the unified HrisGroup fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created HrisGroup.

### Example Usage

<!-- UsageSnippet language="go" operationID="createHrisGroup" method="post" path="/hris/{connection_id}/group" example="hris_group" -->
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

    res, err := s.Group.CreateHrisGroup(ctx, operations.CreateHrisGroupRequest{
        HrisGroup: shared.HrisGroup{
            CreatedAt: types.MustNewTimeFromString("2023-11-01T13:13:40.714Z"),
            Description: unifiedgosdk.Pointer("Umbra comptus temporibus."),
            ID: unifiedgosdk.Pointer("8222588d-cf8b-451a-a146-12016fa7a6a7"),
            IsActive: unifiedgosdk.Pointer(false),
            Metadata: []shared.HrisMetadata{},
            Name: unifiedgosdk.Pointer("Computers"),
            Type: shared.HrisGroupTypeBranch.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-07-17T14:57:12.448Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.HrisGroup != nil {
        switch res.HrisGroup.Mapped.Type {
            case shared.HrisGroupMappedTypeMapOfAny:
                // res.HrisGroup.Mapped.MapOfAny is populated
            case shared.HrisGroupMappedTypeStr:
                // res.HrisGroup.Mapped.Str is populated
            case shared.HrisGroupMappedTypeNumber:
                // res.HrisGroup.Mapped.Number is populated
            case shared.HrisGroupMappedTypeBoolean:
                // res.HrisGroup.Mapped.Boolean is populated
            case shared.HrisGroupMappedTypeArrayOfHrisGroup5:
                // res.HrisGroup.Mapped.ArrayOfHrisGroup5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.CreateHrisGroupRequest](../../pkg/models/operations/createhrisgrouprequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.CreateHrisGroupResponse](../../pkg/models/operations/createhrisgroupresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreateScimGroups

Create group

### Example Usage

<!-- UsageSnippet language="go" operationID="createScimGroups" method="post" path="/scim/{connection_id}/groups" -->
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

    res, err := s.Group.CreateScimGroups(ctx, operations.CreateScimGroupsRequest{
        ScimGroup: shared.ScimGroup{
            DisplayName: "Nina.Tremblay",
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ScimGroup != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.CreateScimGroupsRequest](../../pkg/models/operations/createscimgroupsrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.CreateScimGroupsResponse](../../pkg/models/operations/createscimgroupsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetAdsGroup

Retrieves a single AdsGroup by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getAdsGroup" method="get" path="/ads/{connection_id}/group/{id}" -->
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

    res, err := s.Group.GetAdsGroup(ctx, operations.GetAdsGroupRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsGroup != nil {
        switch res.AdsGroup.Mapped.Type {
            case shared.AdsGroupMappedTypeMapOfAny:
                // res.AdsGroup.Mapped.MapOfAny is populated
            case shared.AdsGroupMappedTypeStr:
                // res.AdsGroup.Mapped.Str is populated
            case shared.AdsGroupMappedTypeNumber:
                // res.AdsGroup.Mapped.Number is populated
            case shared.AdsGroupMappedTypeBoolean:
                // res.AdsGroup.Mapped.Boolean is populated
            case shared.AdsGroupMappedTypeArrayOfAdsGroup5:
                // res.AdsGroup.Mapped.ArrayOfAdsGroup5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `ctx`                                                                              | [context.Context](https://pkg.go.dev/context#Context)                              | :heavy_check_mark:                                                                 | The context to use for the request.                                                |
| `request`                                                                          | [operations.GetAdsGroupRequest](../../pkg/models/operations/getadsgrouprequest.md) | :heavy_check_mark:                                                                 | The request object to use for the request.                                         |
| `opts`                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                       | :heavy_minus_sign:                                                                 | The options for this request.                                                      |

### Response

**[*operations.GetAdsGroupResponse](../../pkg/models/operations/getadsgroupresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetClubsGroup

Retrieves a single ClubsGroup by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getClubsGroup" method="get" path="/clubs/{connection_id}/group/{id}" -->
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

    res, err := s.Group.GetClubsGroup(ctx, operations.GetClubsGroupRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ClubsGroup != nil {
        switch res.ClubsGroup.Mapped.Type {
            case shared.ClubsGroupMappedTypeMapOfAny:
                // res.ClubsGroup.Mapped.MapOfAny is populated
            case shared.ClubsGroupMappedTypeStr:
                // res.ClubsGroup.Mapped.Str is populated
            case shared.ClubsGroupMappedTypeNumber:
                // res.ClubsGroup.Mapped.Number is populated
            case shared.ClubsGroupMappedTypeBoolean:
                // res.ClubsGroup.Mapped.Boolean is populated
            case shared.ClubsGroupMappedTypeArrayOfClubsGroup5:
                // res.ClubsGroup.Mapped.ArrayOfClubsGroup5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `ctx`                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                  | :heavy_check_mark:                                                                     | The context to use for the request.                                                    |
| `request`                                                                              | [operations.GetClubsGroupRequest](../../pkg/models/operations/getclubsgrouprequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `opts`                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                           | :heavy_minus_sign:                                                                     | The options for this request.                                                          |

### Response

**[*operations.GetClubsGroupResponse](../../pkg/models/operations/getclubsgroupresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetHrisGroup

Retrieves a single HrisGroup by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getHrisGroup" method="get" path="/hris/{connection_id}/group/{id}" -->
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

    res, err := s.Group.GetHrisGroup(ctx, operations.GetHrisGroupRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.HrisGroup != nil {
        switch res.HrisGroup.Mapped.Type {
            case shared.HrisGroupMappedTypeMapOfAny:
                // res.HrisGroup.Mapped.MapOfAny is populated
            case shared.HrisGroupMappedTypeStr:
                // res.HrisGroup.Mapped.Str is populated
            case shared.HrisGroupMappedTypeNumber:
                // res.HrisGroup.Mapped.Number is populated
            case shared.HrisGroupMappedTypeBoolean:
                // res.HrisGroup.Mapped.Boolean is populated
            case shared.HrisGroupMappedTypeArrayOfHrisGroup5:
                // res.HrisGroup.Mapped.ArrayOfHrisGroup5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                            | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `ctx`                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                | :heavy_check_mark:                                                                   | The context to use for the request.                                                  |
| `request`                                                                            | [operations.GetHrisGroupRequest](../../pkg/models/operations/gethrisgrouprequest.md) | :heavy_check_mark:                                                                   | The request object to use for the request.                                           |
| `opts`                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                         | :heavy_minus_sign:                                                                   | The options for this request.                                                        |

### Response

**[*operations.GetHrisGroupResponse](../../pkg/models/operations/gethrisgroupresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetScimGroups

Get group

### Example Usage

<!-- UsageSnippet language="go" operationID="getScimGroups" method="get" path="/scim/{connection_id}/groups/{id}" -->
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

    res, err := s.Group.GetScimGroups(ctx, operations.GetScimGroupsRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ScimGroup != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `ctx`                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                  | :heavy_check_mark:                                                                     | The context to use for the request.                                                    |
| `request`                                                                              | [operations.GetScimGroupsRequest](../../pkg/models/operations/getscimgroupsrequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `opts`                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                           | :heavy_minus_sign:                                                                     | The options for this request.                                                          |

### Response

**[*operations.GetScimGroupsResponse](../../pkg/models/operations/getscimgroupsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListAdsGroups

Returns a list of AdsGroups. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listAdsGroups" method="get" path="/ads/{connection_id}/group" -->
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

    res, err := s.Group.ListAdsGroups(ctx, operations.ListAdsGroupsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsGroups != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `ctx`                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                  | :heavy_check_mark:                                                                     | The context to use for the request.                                                    |
| `request`                                                                              | [operations.ListAdsGroupsRequest](../../pkg/models/operations/listadsgroupsrequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `opts`                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                           | :heavy_minus_sign:                                                                     | The options for this request.                                                          |

### Response

**[*operations.ListAdsGroupsResponse](../../pkg/models/operations/listadsgroupsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListClubsGroups

Returns a list of ClubsGroups. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listClubsGroups" method="get" path="/clubs/{connection_id}/group" -->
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

    res, err := s.Group.ListClubsGroups(ctx, operations.ListClubsGroupsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ClubsGroups != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.ListClubsGroupsRequest](../../pkg/models/operations/listclubsgroupsrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.ListClubsGroupsResponse](../../pkg/models/operations/listclubsgroupsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListHrisGroups

Returns a list of HrisGroups. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listHrisGroups" method="get" path="/hris/{connection_id}/group" -->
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

    res, err := s.Group.ListHrisGroups(ctx, operations.ListHrisGroupsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.HrisGroups != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.ListHrisGroupsRequest](../../pkg/models/operations/listhrisgroupsrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.ListHrisGroupsResponse](../../pkg/models/operations/listhrisgroupsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListScimGroups

List groups

### Example Usage

<!-- UsageSnippet language="go" operationID="listScimGroups" method="get" path="/scim/{connection_id}/groups" -->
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

    res, err := s.Group.ListScimGroups(ctx, operations.ListScimGroupsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ScimGroups != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.ListScimGroupsRequest](../../pkg/models/operations/listscimgroupsrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.ListScimGroupsResponse](../../pkg/models/operations/listscimgroupsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchAdsGroup

Updates the AdsGroup identified by `id`. Provide the unified AdsGroup fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchAdsGroup" method="patch" path="/ads/{connection_id}/group/{id}" example="ads_group" -->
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

    res, err := s.Group.PatchAdsGroup(ctx, operations.PatchAdsGroupRequest{
        AdsGroup: shared.AdsGroup{
            BeneficiaryName: unifiedgosdk.Pointer("Wiza, Pollich-Wiegand and Frami"),
            BidAmount: unifiedgosdk.Pointer[float64](26.16030164062977),
            BudgetAmount: unifiedgosdk.Pointer[float64](5099.175239447504),
            BudgetPeriod: shared.AdsGroupBudgetPeriodMonthly.ToPointer(),
            CreatedAt: types.MustNewTimeFromString("2019-08-29T17:59:41.045Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            EffectiveStatus: shared.AdsGroupEffectiveStatusPaused.ToPointer(),
            EndAt: types.MustNewTimeFromString("2026-08-26T23:14:48.537Z"),
            FinalURL: unifiedgosdk.Pointer("https://extra-large-fort.info"),
            ID: unifiedgosdk.Pointer("9a745919-0c14-4e45-8fd6-923a24fe9767"),
            LanguageLocale: unifiedgosdk.Pointer("fr-FR"),
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Shanahan, Schumm and Emard"),
            StartAt: types.MustNewTimeFromString("2026-03-08T23:25:14.212Z"),
            Status: shared.AdsGroupStatusProcessing.ToPointer(),
            Targeting: &shared.PropertyAdsGroupTargeting{},
            UpdatedAt: types.MustNewTimeFromString("2022-02-04T14:10:19.714Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsGroup != nil {
        switch res.AdsGroup.Mapped.Type {
            case shared.AdsGroupMappedTypeMapOfAny:
                // res.AdsGroup.Mapped.MapOfAny is populated
            case shared.AdsGroupMappedTypeStr:
                // res.AdsGroup.Mapped.Str is populated
            case shared.AdsGroupMappedTypeNumber:
                // res.AdsGroup.Mapped.Number is populated
            case shared.AdsGroupMappedTypeBoolean:
                // res.AdsGroup.Mapped.Boolean is populated
            case shared.AdsGroupMappedTypeArrayOfAdsGroup5:
                // res.AdsGroup.Mapped.ArrayOfAdsGroup5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `ctx`                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                  | :heavy_check_mark:                                                                     | The context to use for the request.                                                    |
| `request`                                                                              | [operations.PatchAdsGroupRequest](../../pkg/models/operations/patchadsgrouprequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `opts`                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                           | :heavy_minus_sign:                                                                     | The options for this request.                                                          |

### Response

**[*operations.PatchAdsGroupResponse](../../pkg/models/operations/patchadsgroupresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchHrisGroup

Updates the HrisGroup identified by `id`. Provide the unified HrisGroup fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchHrisGroup" method="patch" path="/hris/{connection_id}/group/{id}" example="hris_group" -->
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

    res, err := s.Group.PatchHrisGroup(ctx, operations.PatchHrisGroupRequest{
        HrisGroup: shared.HrisGroup{
            CreatedAt: types.MustNewTimeFromString("2023-11-01T13:13:40.714Z"),
            Description: unifiedgosdk.Pointer("Umbra comptus temporibus."),
            ID: unifiedgosdk.Pointer("915cba4b-60f3-4356-918a-a3ac3fa1b2b8"),
            IsActive: unifiedgosdk.Pointer(false),
            Metadata: []shared.HrisMetadata{},
            Name: unifiedgosdk.Pointer("Computers"),
            Type: shared.HrisGroupTypeBranch.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-07-17T14:57:12.454Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.HrisGroup != nil {
        switch res.HrisGroup.Mapped.Type {
            case shared.HrisGroupMappedTypeMapOfAny:
                // res.HrisGroup.Mapped.MapOfAny is populated
            case shared.HrisGroupMappedTypeStr:
                // res.HrisGroup.Mapped.Str is populated
            case shared.HrisGroupMappedTypeNumber:
                // res.HrisGroup.Mapped.Number is populated
            case shared.HrisGroupMappedTypeBoolean:
                // res.HrisGroup.Mapped.Boolean is populated
            case shared.HrisGroupMappedTypeArrayOfHrisGroup5:
                // res.HrisGroup.Mapped.ArrayOfHrisGroup5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.PatchHrisGroupRequest](../../pkg/models/operations/patchhrisgrouprequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.PatchHrisGroupResponse](../../pkg/models/operations/patchhrisgroupresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchScimGroups

Update group

### Example Usage

<!-- UsageSnippet language="go" operationID="patchScimGroups" method="patch" path="/scim/{connection_id}/groups/{id}" -->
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

    res, err := s.Group.PatchScimGroups(ctx, operations.PatchScimGroupsRequest{
        ScimGroup: shared.ScimGroup{
            DisplayName: "Newell.Hoeger",
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ScimGroup != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.PatchScimGroupsRequest](../../pkg/models/operations/patchscimgroupsrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.PatchScimGroupsResponse](../../pkg/models/operations/patchscimgroupsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveAdsGroup

Deletes the AdsGroup identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeAdsGroup" method="delete" path="/ads/{connection_id}/group/{id}" -->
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

    res, err := s.Group.RemoveAdsGroup(ctx, operations.RemoveAdsGroupRequest{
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

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.RemoveAdsGroupRequest](../../pkg/models/operations/removeadsgrouprequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.RemoveAdsGroupResponse](../../pkg/models/operations/removeadsgroupresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveHrisGroup

Deletes the HrisGroup identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeHrisGroup" method="delete" path="/hris/{connection_id}/group/{id}" -->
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

    res, err := s.Group.RemoveHrisGroup(ctx, operations.RemoveHrisGroupRequest{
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
| `request`                                                                                  | [operations.RemoveHrisGroupRequest](../../pkg/models/operations/removehrisgrouprequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.RemoveHrisGroupResponse](../../pkg/models/operations/removehrisgroupresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveScimGroups

Delete group

### Example Usage

<!-- UsageSnippet language="go" operationID="removeScimGroups" method="delete" path="/scim/{connection_id}/groups/{id}" -->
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

    res, err := s.Group.RemoveScimGroups(ctx, operations.RemoveScimGroupsRequest{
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
| `request`                                                                                    | [operations.RemoveScimGroupsRequest](../../pkg/models/operations/removescimgroupsrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.RemoveScimGroupsResponse](../../pkg/models/operations/removescimgroupsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateAdsGroup

Updates the AdsGroup identified by `id`. Provide the unified AdsGroup fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateAdsGroup" method="put" path="/ads/{connection_id}/group/{id}" example="ads_group" -->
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

    res, err := s.Group.UpdateAdsGroup(ctx, operations.UpdateAdsGroupRequest{
        AdsGroup: shared.AdsGroup{
            BeneficiaryName: unifiedgosdk.Pointer("Wiza, Pollich-Wiegand and Frami"),
            BidAmount: unifiedgosdk.Pointer[float64](26.16030164062977),
            BudgetAmount: unifiedgosdk.Pointer[float64](5099.175239447504),
            BudgetPeriod: shared.AdsGroupBudgetPeriodMonthly.ToPointer(),
            CreatedAt: types.MustNewTimeFromString("2019-08-29T17:59:41.045Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            EffectiveStatus: shared.AdsGroupEffectiveStatusPaused.ToPointer(),
            EndAt: types.MustNewTimeFromString("2026-08-26T23:14:48.537Z"),
            FinalURL: unifiedgosdk.Pointer("https://extra-large-fort.info"),
            ID: unifiedgosdk.Pointer("9a745919-0c14-4e45-8fd6-923a24fe9767"),
            LanguageLocale: unifiedgosdk.Pointer("fr-FR"),
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Shanahan, Schumm and Emard"),
            StartAt: types.MustNewTimeFromString("2026-03-08T23:25:14.212Z"),
            Status: shared.AdsGroupStatusProcessing.ToPointer(),
            Targeting: &shared.PropertyAdsGroupTargeting{},
            UpdatedAt: types.MustNewTimeFromString("2022-02-04T14:10:19.714Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsGroup != nil {
        switch res.AdsGroup.Mapped.Type {
            case shared.AdsGroupMappedTypeMapOfAny:
                // res.AdsGroup.Mapped.MapOfAny is populated
            case shared.AdsGroupMappedTypeStr:
                // res.AdsGroup.Mapped.Str is populated
            case shared.AdsGroupMappedTypeNumber:
                // res.AdsGroup.Mapped.Number is populated
            case shared.AdsGroupMappedTypeBoolean:
                // res.AdsGroup.Mapped.Boolean is populated
            case shared.AdsGroupMappedTypeArrayOfAdsGroup5:
                // res.AdsGroup.Mapped.ArrayOfAdsGroup5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.UpdateAdsGroupRequest](../../pkg/models/operations/updateadsgrouprequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.UpdateAdsGroupResponse](../../pkg/models/operations/updateadsgroupresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateHrisGroup

Updates the HrisGroup identified by `id`. Provide the unified HrisGroup fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateHrisGroup" method="put" path="/hris/{connection_id}/group/{id}" example="hris_group" -->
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

    res, err := s.Group.UpdateHrisGroup(ctx, operations.UpdateHrisGroupRequest{
        HrisGroup: shared.HrisGroup{
            CreatedAt: types.MustNewTimeFromString("2023-11-01T13:13:40.714Z"),
            Description: unifiedgosdk.Pointer("Umbra comptus temporibus."),
            ID: unifiedgosdk.Pointer("915cba4b-60f3-4356-918a-a3ac3fa1b2b8"),
            IsActive: unifiedgosdk.Pointer(false),
            Metadata: []shared.HrisMetadata{},
            Name: unifiedgosdk.Pointer("Computers"),
            Type: shared.HrisGroupTypeBranch.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-07-17T14:57:12.454Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.HrisGroup != nil {
        switch res.HrisGroup.Mapped.Type {
            case shared.HrisGroupMappedTypeMapOfAny:
                // res.HrisGroup.Mapped.MapOfAny is populated
            case shared.HrisGroupMappedTypeStr:
                // res.HrisGroup.Mapped.Str is populated
            case shared.HrisGroupMappedTypeNumber:
                // res.HrisGroup.Mapped.Number is populated
            case shared.HrisGroupMappedTypeBoolean:
                // res.HrisGroup.Mapped.Boolean is populated
            case shared.HrisGroupMappedTypeArrayOfHrisGroup5:
                // res.HrisGroup.Mapped.ArrayOfHrisGroup5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.UpdateHrisGroupRequest](../../pkg/models/operations/updatehrisgrouprequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.UpdateHrisGroupResponse](../../pkg/models/operations/updatehrisgroupresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateScimGroups

Update group

### Example Usage

<!-- UsageSnippet language="go" operationID="updateScimGroups" method="put" path="/scim/{connection_id}/groups/{id}" -->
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

    res, err := s.Group.UpdateScimGroups(ctx, operations.UpdateScimGroupsRequest{
        ScimGroup: shared.ScimGroup{
            DisplayName: "Reynold90",
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ScimGroup != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.UpdateScimGroupsRequest](../../pkg/models/operations/updatescimgroupsrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.UpdateScimGroupsResponse](../../pkg/models/operations/updatescimgroupsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |