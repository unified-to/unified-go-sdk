# Campaign

## Overview

### Available Operations

* [CreateAdsCampaign](#createadscampaign) - Create a campaign
* [CreateMartechCampaign](#createmartechcampaign) - Create a campaign
* [GetAdsCampaign](#getadscampaign) - Retrieve a campaign
* [GetMartechCampaign](#getmartechcampaign) - Retrieve a campaign
* [ListAdsCampaigns](#listadscampaigns) - List all campaigns
* [ListMartechCampaigns](#listmartechcampaigns) - List all campaigns
* [PatchAdsCampaign](#patchadscampaign) - Update a campaign
* [PatchMartechCampaign](#patchmartechcampaign) - Update a campaign
* [RemoveAdsCampaign](#removeadscampaign) - Remove a campaign
* [RemoveMartechCampaign](#removemartechcampaign) - Remove a campaign
* [UpdateAdsCampaign](#updateadscampaign) - Update a campaign
* [UpdateMartechCampaign](#updatemartechcampaign) - Update a campaign

## CreateAdsCampaign

Creates a AdsCampaign. Provide the unified AdsCampaign fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsCampaign.

### Example Usage

<!-- UsageSnippet language="go" operationID="createAdsCampaign" method="post" path="/ads/{connection_id}/campaign" example="ads_campaign" -->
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

    res, err := s.Campaign.CreateAdsCampaign(ctx, operations.CreateAdsCampaignRequest{
        AdsCampaign: shared.AdsCampaign{
            BudgetAmount: unifiedgosdk.Pointer[float64](8743.179536121897),
            BudgetPeriod: shared.BudgetPeriodMonthly.ToPointer(),
            Category: unifiedgosdk.Pointer("CREDIT"),
            CreatedAt: types.MustNewTimeFromString("2022-05-21T08:51:41.868Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            EffectiveStatus: shared.AdsCampaignEffectiveStatusNotEligible.ToPointer(),
            EndAt: types.MustNewTimeFromString("2025-07-15T12:02:55.629Z"),
            ID: unifiedgosdk.Pointer("641a7baa-1ee9-4e29-9022-efdd564aca25"),
            Labels: []string{
                "adsuesco",
            },
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Davis-Ziemann - Gerhold"),
            StartAt: types.MustNewTimeFromString("2022-07-23T21:49:13.418Z"),
            Status: shared.AdsCampaignStatusProcessingFailed.ToPointer(),
            Targeting: &shared.PropertyAdsCampaignTargeting{},
            TotalSpendAmount: unifiedgosdk.Pointer[float64](2349.8642875347286),
            UpdatedAt: types.MustNewTimeFromString("2026-02-23T17:53:57.841Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsCampaign != nil {
        switch res.AdsCampaign.Mapped.Type {
            case shared.AdsCampaignMappedTypeMapOfAny:
                // res.AdsCampaign.Mapped.MapOfAny is populated
            case shared.AdsCampaignMappedTypeStr:
                // res.AdsCampaign.Mapped.Str is populated
            case shared.AdsCampaignMappedTypeNumber:
                // res.AdsCampaign.Mapped.Number is populated
            case shared.AdsCampaignMappedTypeBoolean:
                // res.AdsCampaign.Mapped.Boolean is populated
            case shared.AdsCampaignMappedTypeArrayOfAdsCampaign5:
                // res.AdsCampaign.Mapped.ArrayOfAdsCampaign5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.CreateAdsCampaignRequest](../../pkg/models/operations/createadscampaignrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.CreateAdsCampaignResponse](../../pkg/models/operations/createadscampaignresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreateMartechCampaign

Creates a MarketingCampaign. Provide the unified MarketingCampaign fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created MarketingCampaign.

### Example Usage

<!-- UsageSnippet language="go" operationID="createMartechCampaign" method="post" path="/martech/{connection_id}/campaign" example="martech_campaign" -->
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

    res, err := s.Campaign.CreateMartechCampaign(ctx, operations.CreateMartechCampaignRequest{
        MarketingCampaign: shared.MarketingCampaign{
            CreatedAt: types.MustNewTimeFromString("2019-05-19T11:18:15.589Z"),
            FromEmail: unifiedgosdk.Pointer("liana.dare@gmail.com"),
            FromName: unifiedgosdk.Pointer("Liana Dare"),
            ID: unifiedgosdk.Pointer("a3ad4ff8-84b3-4670-b654-c5c57ba59a97"),
            Metadata: []shared.MarketingMetadata{},
            Name: unifiedgosdk.Pointer("Sumo trepide utpote conculco tibi solio supplanto."),
            PreviewText: unifiedgosdk.Pointer("Spoliatio tamen strues auxilium benigne tempus error eaque suasoria soleo tergeo contra solutio vilitas."),
            ReplyToEmail: unifiedgosdk.Pointer("liana.dare@icloud.com"),
            SendAt: types.MustNewTimeFromString("2024-01-23T21:19:26.708Z"),
            Status: shared.MarketingCampaignStatusScheduled.ToPointer(),
            SubjectLine: unifiedgosdk.Pointer("Tibi volo auctus votum ver umbra corroboro."),
            Type: unifiedgosdk.Pointer("absplit"),
            UpdatedAt: types.MustNewTimeFromString("2022-07-19T03:57:54.654Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.MarketingCampaign != nil {
        switch res.MarketingCampaign.Mapped.Type {
            case shared.MarketingCampaignMappedTypeMapOfAny:
                // res.MarketingCampaign.Mapped.MapOfAny is populated
            case shared.MarketingCampaignMappedTypeStr:
                // res.MarketingCampaign.Mapped.Str is populated
            case shared.MarketingCampaignMappedTypeNumber:
                // res.MarketingCampaign.Mapped.Number is populated
            case shared.MarketingCampaignMappedTypeBoolean:
                // res.MarketingCampaign.Mapped.Boolean is populated
            case shared.MarketingCampaignMappedTypeArrayOfMarketingCampaign5:
                // res.MarketingCampaign.Mapped.ArrayOfMarketingCampaign5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.CreateMartechCampaignRequest](../../pkg/models/operations/createmartechcampaignrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.CreateMartechCampaignResponse](../../pkg/models/operations/createmartechcampaignresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetAdsCampaign

Retrieves a single AdsCampaign by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getAdsCampaign" method="get" path="/ads/{connection_id}/campaign/{id}" -->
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

    res, err := s.Campaign.GetAdsCampaign(ctx, operations.GetAdsCampaignRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsCampaign != nil {
        switch res.AdsCampaign.Mapped.Type {
            case shared.AdsCampaignMappedTypeMapOfAny:
                // res.AdsCampaign.Mapped.MapOfAny is populated
            case shared.AdsCampaignMappedTypeStr:
                // res.AdsCampaign.Mapped.Str is populated
            case shared.AdsCampaignMappedTypeNumber:
                // res.AdsCampaign.Mapped.Number is populated
            case shared.AdsCampaignMappedTypeBoolean:
                // res.AdsCampaign.Mapped.Boolean is populated
            case shared.AdsCampaignMappedTypeArrayOfAdsCampaign5:
                // res.AdsCampaign.Mapped.ArrayOfAdsCampaign5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.GetAdsCampaignRequest](../../pkg/models/operations/getadscampaignrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.GetAdsCampaignResponse](../../pkg/models/operations/getadscampaignresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetMartechCampaign

Retrieves a single MarketingCampaign by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getMartechCampaign" method="get" path="/martech/{connection_id}/campaign/{id}" -->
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

    res, err := s.Campaign.GetMartechCampaign(ctx, operations.GetMartechCampaignRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.MarketingCampaign != nil {
        switch res.MarketingCampaign.Mapped.Type {
            case shared.MarketingCampaignMappedTypeMapOfAny:
                // res.MarketingCampaign.Mapped.MapOfAny is populated
            case shared.MarketingCampaignMappedTypeStr:
                // res.MarketingCampaign.Mapped.Str is populated
            case shared.MarketingCampaignMappedTypeNumber:
                // res.MarketingCampaign.Mapped.Number is populated
            case shared.MarketingCampaignMappedTypeBoolean:
                // res.MarketingCampaign.Mapped.Boolean is populated
            case shared.MarketingCampaignMappedTypeArrayOfMarketingCampaign5:
                // res.MarketingCampaign.Mapped.ArrayOfMarketingCampaign5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.GetMartechCampaignRequest](../../pkg/models/operations/getmartechcampaignrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.GetMartechCampaignResponse](../../pkg/models/operations/getmartechcampaignresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListAdsCampaigns

Returns a list of AdsCampaigns. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listAdsCampaigns" method="get" path="/ads/{connection_id}/campaign" -->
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

    res, err := s.Campaign.ListAdsCampaigns(ctx, operations.ListAdsCampaignsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsCampaigns != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.ListAdsCampaignsRequest](../../pkg/models/operations/listadscampaignsrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.ListAdsCampaignsResponse](../../pkg/models/operations/listadscampaignsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListMartechCampaigns

Returns a list of MarketingCampaigns. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listMartechCampaigns" method="get" path="/martech/{connection_id}/campaign" -->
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

    res, err := s.Campaign.ListMartechCampaigns(ctx, operations.ListMartechCampaignsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.MarketingCampaigns != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.ListMartechCampaignsRequest](../../pkg/models/operations/listmartechcampaignsrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.ListMartechCampaignsResponse](../../pkg/models/operations/listmartechcampaignsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchAdsCampaign

Updates the AdsCampaign identified by `id`. Provide the unified AdsCampaign fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchAdsCampaign" method="patch" path="/ads/{connection_id}/campaign/{id}" example="ads_campaign" -->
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

    res, err := s.Campaign.PatchAdsCampaign(ctx, operations.PatchAdsCampaignRequest{
        AdsCampaign: shared.AdsCampaign{
            BudgetAmount: unifiedgosdk.Pointer[float64](8743.179536121897),
            BudgetPeriod: shared.BudgetPeriodMonthly.ToPointer(),
            Category: unifiedgosdk.Pointer("CREDIT"),
            CreatedAt: types.MustNewTimeFromString("2022-05-21T08:51:41.868Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            EffectiveStatus: shared.AdsCampaignEffectiveStatusNotEligible.ToPointer(),
            EndAt: types.MustNewTimeFromString("2025-07-15T12:02:55.710Z"),
            ID: unifiedgosdk.Pointer("799dd8a1-ba1d-4708-b5c5-3301853f7771"),
            Labels: []string{
                "adsuesco",
            },
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Davis-Ziemann - Gerhold"),
            StartAt: types.MustNewTimeFromString("2022-07-23T21:49:13.423Z"),
            Status: shared.AdsCampaignStatusProcessingFailed.ToPointer(),
            Targeting: &shared.PropertyAdsCampaignTargeting{},
            TotalSpendAmount: unifiedgosdk.Pointer[float64](2349.8642875347286),
            UpdatedAt: types.MustNewTimeFromString("2026-02-23T17:53:57.936Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsCampaign != nil {
        switch res.AdsCampaign.Mapped.Type {
            case shared.AdsCampaignMappedTypeMapOfAny:
                // res.AdsCampaign.Mapped.MapOfAny is populated
            case shared.AdsCampaignMappedTypeStr:
                // res.AdsCampaign.Mapped.Str is populated
            case shared.AdsCampaignMappedTypeNumber:
                // res.AdsCampaign.Mapped.Number is populated
            case shared.AdsCampaignMappedTypeBoolean:
                // res.AdsCampaign.Mapped.Boolean is populated
            case shared.AdsCampaignMappedTypeArrayOfAdsCampaign5:
                // res.AdsCampaign.Mapped.ArrayOfAdsCampaign5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.PatchAdsCampaignRequest](../../pkg/models/operations/patchadscampaignrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.PatchAdsCampaignResponse](../../pkg/models/operations/patchadscampaignresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchMartechCampaign

Updates the MarketingCampaign identified by `id`. Provide the unified MarketingCampaign fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchMartechCampaign" method="patch" path="/martech/{connection_id}/campaign/{id}" example="martech_campaign" -->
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

    res, err := s.Campaign.PatchMartechCampaign(ctx, operations.PatchMartechCampaignRequest{
        MarketingCampaign: shared.MarketingCampaign{
            CreatedAt: types.MustNewTimeFromString("2019-05-19T11:18:15.589Z"),
            FromEmail: unifiedgosdk.Pointer("liana.dare@gmail.com"),
            FromName: unifiedgosdk.Pointer("Liana Dare"),
            ID: unifiedgosdk.Pointer("8768a4ae-2ea5-4aa1-aebc-0633d6368ecd"),
            Metadata: []shared.MarketingMetadata{},
            Name: unifiedgosdk.Pointer("Sumo trepide utpote conculco tibi solio supplanto."),
            PreviewText: unifiedgosdk.Pointer("Spoliatio tamen strues auxilium benigne tempus error eaque suasoria soleo tergeo contra solutio vilitas."),
            ReplyToEmail: unifiedgosdk.Pointer("liana.dare@icloud.com"),
            SendAt: types.MustNewTimeFromString("2024-01-23T21:19:26.708Z"),
            Status: shared.MarketingCampaignStatusScheduled.ToPointer(),
            SubjectLine: unifiedgosdk.Pointer("Tibi volo auctus votum ver umbra corroboro."),
            Type: unifiedgosdk.Pointer("absplit"),
            UpdatedAt: types.MustNewTimeFromString("2022-07-19T03:57:54.657Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.MarketingCampaign != nil {
        switch res.MarketingCampaign.Mapped.Type {
            case shared.MarketingCampaignMappedTypeMapOfAny:
                // res.MarketingCampaign.Mapped.MapOfAny is populated
            case shared.MarketingCampaignMappedTypeStr:
                // res.MarketingCampaign.Mapped.Str is populated
            case shared.MarketingCampaignMappedTypeNumber:
                // res.MarketingCampaign.Mapped.Number is populated
            case shared.MarketingCampaignMappedTypeBoolean:
                // res.MarketingCampaign.Mapped.Boolean is populated
            case shared.MarketingCampaignMappedTypeArrayOfMarketingCampaign5:
                // res.MarketingCampaign.Mapped.ArrayOfMarketingCampaign5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.PatchMartechCampaignRequest](../../pkg/models/operations/patchmartechcampaignrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.PatchMartechCampaignResponse](../../pkg/models/operations/patchmartechcampaignresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveAdsCampaign

Deletes the AdsCampaign identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeAdsCampaign" method="delete" path="/ads/{connection_id}/campaign/{id}" -->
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

    res, err := s.Campaign.RemoveAdsCampaign(ctx, operations.RemoveAdsCampaignRequest{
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
| `request`                                                                                      | [operations.RemoveAdsCampaignRequest](../../pkg/models/operations/removeadscampaignrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.RemoveAdsCampaignResponse](../../pkg/models/operations/removeadscampaignresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveMartechCampaign

Deletes the MarketingCampaign identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeMartechCampaign" method="delete" path="/martech/{connection_id}/campaign/{id}" -->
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

    res, err := s.Campaign.RemoveMartechCampaign(ctx, operations.RemoveMartechCampaignRequest{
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

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.RemoveMartechCampaignRequest](../../pkg/models/operations/removemartechcampaignrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.RemoveMartechCampaignResponse](../../pkg/models/operations/removemartechcampaignresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateAdsCampaign

Updates the AdsCampaign identified by `id`. Provide the unified AdsCampaign fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateAdsCampaign" method="put" path="/ads/{connection_id}/campaign/{id}" example="ads_campaign" -->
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

    res, err := s.Campaign.UpdateAdsCampaign(ctx, operations.UpdateAdsCampaignRequest{
        AdsCampaign: shared.AdsCampaign{
            BudgetAmount: unifiedgosdk.Pointer[float64](8743.179536121897),
            BudgetPeriod: shared.BudgetPeriodMonthly.ToPointer(),
            Category: unifiedgosdk.Pointer("CREDIT"),
            CreatedAt: types.MustNewTimeFromString("2022-05-21T08:51:41.868Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            EffectiveStatus: shared.AdsCampaignEffectiveStatusNotEligible.ToPointer(),
            EndAt: types.MustNewTimeFromString("2025-07-15T12:02:55.710Z"),
            ID: unifiedgosdk.Pointer("799dd8a1-ba1d-4708-b5c5-3301853f7771"),
            Labels: []string{
                "adsuesco",
            },
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Davis-Ziemann - Gerhold"),
            StartAt: types.MustNewTimeFromString("2022-07-23T21:49:13.423Z"),
            Status: shared.AdsCampaignStatusProcessingFailed.ToPointer(),
            Targeting: &shared.PropertyAdsCampaignTargeting{},
            TotalSpendAmount: unifiedgosdk.Pointer[float64](2349.8642875347286),
            UpdatedAt: types.MustNewTimeFromString("2026-02-23T17:53:57.936Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsCampaign != nil {
        switch res.AdsCampaign.Mapped.Type {
            case shared.AdsCampaignMappedTypeMapOfAny:
                // res.AdsCampaign.Mapped.MapOfAny is populated
            case shared.AdsCampaignMappedTypeStr:
                // res.AdsCampaign.Mapped.Str is populated
            case shared.AdsCampaignMappedTypeNumber:
                // res.AdsCampaign.Mapped.Number is populated
            case shared.AdsCampaignMappedTypeBoolean:
                // res.AdsCampaign.Mapped.Boolean is populated
            case shared.AdsCampaignMappedTypeArrayOfAdsCampaign5:
                // res.AdsCampaign.Mapped.ArrayOfAdsCampaign5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.UpdateAdsCampaignRequest](../../pkg/models/operations/updateadscampaignrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.UpdateAdsCampaignResponse](../../pkg/models/operations/updateadscampaignresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateMartechCampaign

Updates the MarketingCampaign identified by `id`. Provide the unified MarketingCampaign fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateMartechCampaign" method="put" path="/martech/{connection_id}/campaign/{id}" example="martech_campaign" -->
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

    res, err := s.Campaign.UpdateMartechCampaign(ctx, operations.UpdateMartechCampaignRequest{
        MarketingCampaign: shared.MarketingCampaign{
            CreatedAt: types.MustNewTimeFromString("2019-05-19T11:18:15.589Z"),
            FromEmail: unifiedgosdk.Pointer("liana.dare@gmail.com"),
            FromName: unifiedgosdk.Pointer("Liana Dare"),
            ID: unifiedgosdk.Pointer("8768a4ae-2ea5-4aa1-aebc-0633d6368ecd"),
            Metadata: []shared.MarketingMetadata{},
            Name: unifiedgosdk.Pointer("Sumo trepide utpote conculco tibi solio supplanto."),
            PreviewText: unifiedgosdk.Pointer("Spoliatio tamen strues auxilium benigne tempus error eaque suasoria soleo tergeo contra solutio vilitas."),
            ReplyToEmail: unifiedgosdk.Pointer("liana.dare@icloud.com"),
            SendAt: types.MustNewTimeFromString("2024-01-23T21:19:26.708Z"),
            Status: shared.MarketingCampaignStatusScheduled.ToPointer(),
            SubjectLine: unifiedgosdk.Pointer("Tibi volo auctus votum ver umbra corroboro."),
            Type: unifiedgosdk.Pointer("absplit"),
            UpdatedAt: types.MustNewTimeFromString("2022-07-19T03:57:54.657Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.MarketingCampaign != nil {
        switch res.MarketingCampaign.Mapped.Type {
            case shared.MarketingCampaignMappedTypeMapOfAny:
                // res.MarketingCampaign.Mapped.MapOfAny is populated
            case shared.MarketingCampaignMappedTypeStr:
                // res.MarketingCampaign.Mapped.Str is populated
            case shared.MarketingCampaignMappedTypeNumber:
                // res.MarketingCampaign.Mapped.Number is populated
            case shared.MarketingCampaignMappedTypeBoolean:
                // res.MarketingCampaign.Mapped.Boolean is populated
            case shared.MarketingCampaignMappedTypeArrayOfMarketingCampaign5:
                // res.MarketingCampaign.Mapped.ArrayOfMarketingCampaign5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.UpdateMartechCampaignRequest](../../pkg/models/operations/updatemartechcampaignrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.UpdateMartechCampaignResponse](../../pkg/models/operations/updatemartechcampaignresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |