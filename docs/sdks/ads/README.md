# Ads

## Overview

### Available Operations

* [CreateAdsAd](#createadsad) - Create an ad
* [CreateAdsAsset](#createadsasset) - Create an asset
* [CreateAdsAudience](#createadsaudience) - Create an audience
* [CreateAdsAudiencemember](#createadsaudiencemember) - Create an audiencemember
* [CreateAdsCampaign](#createadscampaign) - Create a campaign
* [CreateAdsConversion](#createadsconversion) - Create a conversion
* [CreateAdsConversionevent](#createadsconversionevent) - Create a conversionevent
* [CreateAdsCreative](#createadscreative) - Create a creative
* [CreateAdsGroup](#createadsgroup) - Create a group
* [CreateAdsInsertionorder](#createadsinsertionorder) - Create an insertionorder
* [CreateAdsKeyword](#createadskeyword) - Create a keyword
* [CreateAdsOrganization](#createadsorganization) - Create an organization
* [GetAdsAd](#getadsad) - Retrieve an ad
* [GetAdsAsset](#getadsasset) - Retrieve an asset
* [GetAdsAudience](#getadsaudience) - Retrieve an audience
* [GetAdsCampaign](#getadscampaign) - Retrieve a campaign
* [GetAdsConversion](#getadsconversion) - Retrieve a conversion
* [GetAdsCreative](#getadscreative) - Retrieve a creative
* [GetAdsGroup](#getadsgroup) - Retrieve a group
* [GetAdsInsertionorder](#getadsinsertionorder) - Retrieve an insertionorder
* [GetAdsInventory](#getadsinventory) - Retrieve an inventory
* [GetAdsKeyword](#getadskeyword) - Retrieve a keyword
* [GetAdsOrganization](#getadsorganization) - Retrieve an organization
* [GetAdsPromoted](#getadspromoted) - Retrieve a promoted
* [GetAdsTarget](#getadstarget) - Retrieve a target
* [ListAdsAds](#listadsads) - List all ads
* [ListAdsAssets](#listadsassets) - List all assets
* [ListAdsAudiences](#listadsaudiences) - List all audiences
* [ListAdsCampaigns](#listadscampaigns) - List all campaigns
* [ListAdsConversions](#listadsconversions) - List all conversions
* [ListAdsCreatives](#listadscreatives) - List all creatives
* [ListAdsGroups](#listadsgroups) - List all groups
* [ListAdsInsertionorders](#listadsinsertionorders) - List all insertionorders
* [ListAdsInventories](#listadsinventories) - List all inventories
* [ListAdsKeywords](#listadskeywords) - List all keywords
* [ListAdsOrganizations](#listadsorganizations) - List all organizations
* [ListAdsPromoteds](#listadspromoteds) - List all promoteds
* [ListAdsReports](#listadsreports) - List all reports
* [ListAdsTargets](#listadstargets) - List all targets
* [PatchAdsAd](#patchadsad) - Update an ad
* [PatchAdsAsset](#patchadsasset) - Update an asset
* [PatchAdsAudience](#patchadsaudience) - Update an audience
* [PatchAdsCampaign](#patchadscampaign) - Update a campaign
* [PatchAdsConversion](#patchadsconversion) - Update a conversion
* [PatchAdsCreative](#patchadscreative) - Update a creative
* [PatchAdsGroup](#patchadsgroup) - Update a group
* [PatchAdsInsertionorder](#patchadsinsertionorder) - Update an insertionorder
* [PatchAdsKeyword](#patchadskeyword) - Update a keyword
* [PatchAdsOrganization](#patchadsorganization) - Update an organization
* [RemoveAdsAd](#removeadsad) - Remove an ad
* [RemoveAdsAudience](#removeadsaudience) - Remove an audience
* [RemoveAdsCampaign](#removeadscampaign) - Remove a campaign
* [RemoveAdsConversion](#removeadsconversion) - Remove a conversion
* [RemoveAdsCreative](#removeadscreative) - Remove a creative
* [RemoveAdsGroup](#removeadsgroup) - Remove a group
* [RemoveAdsInsertionorder](#removeadsinsertionorder) - Remove an insertionorder
* [RemoveAdsKeyword](#removeadskeyword) - Remove a keyword
* [RemoveAdsOrganization](#removeadsorganization) - Remove an organization
* [UpdateAdsAd](#updateadsad) - Update an ad
* [UpdateAdsAsset](#updateadsasset) - Update an asset
* [UpdateAdsAudience](#updateadsaudience) - Update an audience
* [UpdateAdsCampaign](#updateadscampaign) - Update a campaign
* [UpdateAdsConversion](#updateadsconversion) - Update a conversion
* [UpdateAdsCreative](#updateadscreative) - Update a creative
* [UpdateAdsGroup](#updateadsgroup) - Update a group
* [UpdateAdsInsertionorder](#updateadsinsertionorder) - Update an insertionorder
* [UpdateAdsKeyword](#updateadskeyword) - Update a keyword
* [UpdateAdsOrganization](#updateadsorganization) - Update an organization

## CreateAdsAd

Creates a AdsAd. Provide the unified AdsAd fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsAd.

### Example Usage

<!-- UsageSnippet language="go" operationID="createAdsAd" method="post" path="/ads/{connection_id}/ad" example="ads_ad" -->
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

    res, err := s.Ads.CreateAdsAd(ctx, operations.CreateAdsAdRequest{
        AdsAd: shared.AdsAd{
            AdCopy: unifiedgosdk.Pointer("Unde ultio vilicus auditor capio reiciendis adsum paulatim admoveo. Collum accommodo adficio capto sed accedo vespillo carpo dolor decet. Comptus tenuis torqueo cum tergeo comedo colo adeo."),
            AdType: shared.AdTypeSocial.ToPointer(),
            AdvertiserName: unifiedgosdk.Pointer("Johnson, Dach and Gerlach"),
            CreatedAt: types.MustNewTimeFromString("2022-11-08T03:38:20.978Z"),
            CreativeAssetURL: unifiedgosdk.Pointer("https://picsum.photos/seed/RjqoANMizQ/2569/2440"),
            Description: unifiedgosdk.Pointer("Adulescens cursim clam vorago fugiat amitto tardus bibo."),
            EffectiveStatus: shared.EffectiveStatusRemoved.ToPointer(),
            FinalURL: unifiedgosdk.Pointer("https://tight-horde.biz"),
            ID: unifiedgosdk.Pointer("09ca4c13-d325-4e75-89ab-5a95d4faa949"),
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Rau, Runolfsson and Leannon"),
            Status: shared.AdsAdStatusArchived.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-07-15T10:28:27.760Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsAd != nil {
        switch res.AdsAd.Mapped.Type {
            case shared.AdsAdMappedTypeMapOfAny:
                // res.AdsAd.Mapped.MapOfAny is populated
            case shared.AdsAdMappedTypeStr:
                // res.AdsAd.Mapped.Str is populated
            case shared.AdsAdMappedTypeNumber:
                // res.AdsAd.Mapped.Number is populated
            case shared.AdsAdMappedTypeBoolean:
                // res.AdsAd.Mapped.Boolean is populated
            case shared.AdsAdMappedTypeArrayOfAdsAd5:
                // res.AdsAd.Mapped.ArrayOfAdsAd5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `ctx`                                                                              | [context.Context](https://pkg.go.dev/context#Context)                              | :heavy_check_mark:                                                                 | The context to use for the request.                                                |
| `request`                                                                          | [operations.CreateAdsAdRequest](../../pkg/models/operations/createadsadrequest.md) | :heavy_check_mark:                                                                 | The request object to use for the request.                                         |
| `opts`                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                       | :heavy_minus_sign:                                                                 | The options for this request.                                                      |

### Response

**[*operations.CreateAdsAdResponse](../../pkg/models/operations/createadsadresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreateAdsAsset

Creates a AdsAsset. Provide the unified AdsAsset fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsAsset.

### Example Usage

<!-- UsageSnippet language="go" operationID="createAdsAsset" method="post" path="/ads/{connection_id}/asset" example="ads_asset" -->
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

    res, err := s.Ads.CreateAdsAsset(ctx, operations.CreateAdsAssetRequest{
        AdsAsset: shared.AdsAsset{
            CreatedAt: types.MustNewTimeFromString("2020-03-27T20:14:38.603Z"),
            Descriptions: []string{
                "incidunt terga nobis",
                "talus coma alienus",
            },
            FinalURL: unifiedgosdk.Pointer("https://distant-rosemary.org/"),
            ID: unifiedgosdk.Pointer("c7ef6ca8-6304-477e-9926-1ec6a020e80d"),
            IsOrganizationLevel: unifiedgosdk.Pointer(false),
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Gibson and Sons"),
            Text: unifiedgosdk.Pointer("Shop now"),
            Type: shared.AdsAssetTypeSitelink.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2020-07-11T20:11:04.842Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsAsset != nil {
        switch res.AdsAsset.Mapped.Type {
            case shared.AdsAssetMappedTypeMapOfAny:
                // res.AdsAsset.Mapped.MapOfAny is populated
            case shared.AdsAssetMappedTypeStr:
                // res.AdsAsset.Mapped.Str is populated
            case shared.AdsAssetMappedTypeNumber:
                // res.AdsAsset.Mapped.Number is populated
            case shared.AdsAssetMappedTypeBoolean:
                // res.AdsAsset.Mapped.Boolean is populated
            case shared.AdsAssetMappedTypeArrayOfAdsAsset5:
                // res.AdsAsset.Mapped.ArrayOfAdsAsset5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.CreateAdsAssetRequest](../../pkg/models/operations/createadsassetrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.CreateAdsAssetResponse](../../pkg/models/operations/createadsassetresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreateAdsAudience

Creates a AdsAudience. Provide the unified AdsAudience fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsAudience.

### Example Usage

<!-- UsageSnippet language="go" operationID="createAdsAudience" method="post" path="/ads/{connection_id}/audience" example="ads_audience" -->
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

    res, err := s.Ads.CreateAdsAudience(ctx, operations.CreateAdsAudienceRequest{
        AdsAudience: shared.AdsAudience{
            CreatedAt: types.MustNewTimeFromString("2023-11-10T10:18:59.315Z"),
            ID: unifiedgosdk.Pointer("ad3a35cb-5488-4051-aaec-d93ee7850a64"),
            IsReadOnly: unifiedgosdk.Pointer(false),
            MatchRatePercent: unifiedgosdk.Pointer[float64](32.0),
            MembershipDurationDays: unifiedgosdk.Pointer[float64](30.0),
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Customers"),
            Size: unifiedgosdk.Pointer[float64](352652.0),
            Status: shared.AdsAudienceStatusActive.ToPointer(),
            Type: shared.AdsAudienceTypeLookalike.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-09-22T19:38:20.332Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsAudience != nil {
        switch res.AdsAudience.Mapped.Type {
            case shared.AdsAudienceMappedTypeMapOfAny:
                // res.AdsAudience.Mapped.MapOfAny is populated
            case shared.AdsAudienceMappedTypeStr:
                // res.AdsAudience.Mapped.Str is populated
            case shared.AdsAudienceMappedTypeNumber:
                // res.AdsAudience.Mapped.Number is populated
            case shared.AdsAudienceMappedTypeBoolean:
                // res.AdsAudience.Mapped.Boolean is populated
            case shared.AdsAudienceMappedTypeArrayOfAdsAudience5:
                // res.AdsAudience.Mapped.ArrayOfAdsAudience5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.CreateAdsAudienceRequest](../../pkg/models/operations/createadsaudiencerequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.CreateAdsAudienceResponse](../../pkg/models/operations/createadsaudienceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreateAdsAudiencemember

Creates a AdsAudiencemember. Provide the unified AdsAudiencemember fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsAudiencemember.

### Example Usage

<!-- UsageSnippet language="go" operationID="createAdsAudiencemember" method="post" path="/ads/{connection_id}/audiencemember" example="ads_audiencemember" -->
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

    res, err := s.Ads.CreateAdsAudiencemember(ctx, operations.CreateAdsAudiencememberRequest{
        AdsAudiencemember: shared.AdsAudiencemember{
            Action: shared.ActionAdd.ToPointer(),
            CreatedAt: types.MustNewTimeFromString("2021-05-06T13:32:24.653Z"),
            ID: unifiedgosdk.Pointer("2fe6aea5-712c-4a84-bf82-7e3fdc41aeb1"),
            IsHashed: unifiedgosdk.Pointer(false),
            MemberCount: unifiedgosdk.Pointer[float64](4.0),
            Members: []shared.AdsAudiencememberPerson{
                shared.AdsAudiencememberPerson{
                    AdPersonalizationConsent: shared.AdsAudiencememberPersonAdPersonalizationConsentGranted.ToPointer(),
                    AdUserDataConsent: shared.AdsAudiencememberPersonAdUserDataConsentGranted.ToPointer(),
                    CompanyName: unifiedgosdk.Pointer("Crist, Moen and Shanahan"),
                    Country: unifiedgosdk.Pointer("US"),
                    Emails: []string{
                        "Dolly.Johnson30@gmail.com",
                    },
                    FirstName: unifiedgosdk.Pointer("Amber"),
                    JobTitle: unifiedgosdk.Pointer("Chief Assurance Administrator"),
                    LastName: unifiedgosdk.Pointer("O'Reilly"),
                    PostalCode: unifiedgosdk.Pointer("92677"),
                },
                shared.AdsAudiencememberPerson{
                    AdPersonalizationConsent: shared.AdsAudiencememberPersonAdPersonalizationConsentGranted.ToPointer(),
                    AdUserDataConsent: shared.AdsAudiencememberPersonAdUserDataConsentGranted.ToPointer(),
                    Country: unifiedgosdk.Pointer("US"),
                    Emails: []string{
                        "Isabell.Rowe@gmail.com",
                    },
                    FirstName: unifiedgosdk.Pointer("Antoinette"),
                    JobTitle: unifiedgosdk.Pointer("Senior Mobility Officer"),
                    LastName: unifiedgosdk.Pointer("Grady"),
                    PostalCode: unifiedgosdk.Pointer("59733"),
                },
                shared.AdsAudiencememberPerson{
                    AdPersonalizationConsent: shared.AdsAudiencememberPersonAdPersonalizationConsentGranted.ToPointer(),
                    AdUserDataConsent: shared.AdsAudiencememberPersonAdUserDataConsentGranted.ToPointer(),
                    CompanyName: unifiedgosdk.Pointer("Considine, Hyatt and D'Amore"),
                    Country: unifiedgosdk.Pointer("US"),
                    Emails: []string{
                        "Fannie_Veum@hotmail.com",
                    },
                    FirstName: unifiedgosdk.Pointer("Nayeli"),
                    LastName: unifiedgosdk.Pointer("Hoeger"),
                    PostalCode: unifiedgosdk.Pointer("86782"),
                },
                shared.AdsAudiencememberPerson{
                    AdPersonalizationConsent: shared.AdsAudiencememberPersonAdPersonalizationConsentGranted.ToPointer(),
                    AdUserDataConsent: shared.AdsAudiencememberPersonAdUserDataConsentGranted.ToPointer(),
                    Country: unifiedgosdk.Pointer("US"),
                    Emails: []string{
                        "Zelma_Wunsch@gmail.com",
                    },
                    FirstName: unifiedgosdk.Pointer("Gloria"),
                    LastName: unifiedgosdk.Pointer("Bins"),
                    PostalCode: unifiedgosdk.Pointer("23737"),
                },
            },
            Metadata: []shared.AdsMetadata{},
            UpdatedAt: types.MustNewTimeFromString("2025-07-11T09:52:32.486Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsAudiencemember != nil {
        switch res.AdsAudiencemember.Mapped.Type {
            case shared.AdsAudiencememberMappedTypeMapOfAny:
                // res.AdsAudiencemember.Mapped.MapOfAny is populated
            case shared.AdsAudiencememberMappedTypeStr:
                // res.AdsAudiencemember.Mapped.Str is populated
            case shared.AdsAudiencememberMappedTypeNumber:
                // res.AdsAudiencemember.Mapped.Number is populated
            case shared.AdsAudiencememberMappedTypeBoolean:
                // res.AdsAudiencemember.Mapped.Boolean is populated
            case shared.AdsAudiencememberMappedTypeArrayOfAdsAudiencemember5:
                // res.AdsAudiencemember.Mapped.ArrayOfAdsAudiencemember5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                      | :heavy_check_mark:                                                                                         | The context to use for the request.                                                                        |
| `request`                                                                                                  | [operations.CreateAdsAudiencememberRequest](../../pkg/models/operations/createadsaudiencememberrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.CreateAdsAudiencememberResponse](../../pkg/models/operations/createadsaudiencememberresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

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

    res, err := s.Ads.CreateAdsCampaign(ctx, operations.CreateAdsCampaignRequest{
        AdsCampaign: shared.AdsCampaign{
            BudgetAmount: unifiedgosdk.Pointer[float64](8743.179536121897),
            BudgetPeriod: shared.BudgetPeriodMonthly.ToPointer(),
            Category: unifiedgosdk.Pointer("CREDIT"),
            CreatedAt: types.MustNewTimeFromString("2022-05-21T08:51:41.868Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            EffectiveStatus: shared.AdsCampaignEffectiveStatusNotEligible.ToPointer(),
            EndAt: types.MustNewTimeFromString("2025-07-16T03:49:54.802Z"),
            ID: unifiedgosdk.Pointer("d539416d-01b9-41b9-8987-42fd1d591d3b"),
            Labels: []string{
                "adsuesco",
            },
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Davis-Ziemann - Gerhold"),
            StartAt: types.MustNewTimeFromString("2022-07-23T22:41:29.709Z"),
            Status: shared.AdsCampaignStatusProcessingFailed.ToPointer(),
            Targeting: &shared.PropertyAdsCampaignTargeting{},
            TotalSpendAmount: unifiedgosdk.Pointer[float64](2349.8642875347286),
            UpdatedAt: types.MustNewTimeFromString("2026-02-24T12:44:36.182Z"),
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

## CreateAdsConversion

Creates a AdsConversion. Provide the unified AdsConversion fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsConversion.

### Example Usage

<!-- UsageSnippet language="go" operationID="createAdsConversion" method="post" path="/ads/{connection_id}/conversion" example="ads_conversion" -->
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

    res, err := s.Ads.CreateAdsConversion(ctx, operations.CreateAdsConversionRequest{
        AdsConversion: shared.AdsConversion{
            Category: shared.AdsConversionCategoryDownload.ToPointer(),
            CountType: shared.CountTypeOne.ToPointer(),
            CreatedAt: types.MustNewTimeFromString("2023-01-11T01:33:27.791Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            DefaultValueAmount: unifiedgosdk.Pointer[float64](61.52031909348443),
            ID: unifiedgosdk.Pointer("75ce4a18-481f-45a5-9405-267706295047"),
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Phone call"),
            PostClickWindowDays: unifiedgosdk.Pointer[float64](30.0),
            PostViewWindowDays: unifiedgosdk.Pointer[float64](1.0),
            Status: shared.AdsConversionStatusActive.ToPointer(),
            Type: shared.AdsConversionTypeOther.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-10-31T10:21:14.991Z"),
            URLRules: []shared.AdsConversionURLRule{
                shared.AdsConversionURLRule{
                    MatchType: shared.MatchTypeContains,
                    Value: "thank-you",
                },
            },
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsConversion != nil {
        switch res.AdsConversion.Mapped.Type {
            case shared.AdsConversionMappedTypeMapOfAny:
                // res.AdsConversion.Mapped.MapOfAny is populated
            case shared.AdsConversionMappedTypeStr:
                // res.AdsConversion.Mapped.Str is populated
            case shared.AdsConversionMappedTypeNumber:
                // res.AdsConversion.Mapped.Number is populated
            case shared.AdsConversionMappedTypeBoolean:
                // res.AdsConversion.Mapped.Boolean is populated
            case shared.AdsConversionMappedTypeArrayOfAdsConversion5:
                // res.AdsConversion.Mapped.ArrayOfAdsConversion5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.CreateAdsConversionRequest](../../pkg/models/operations/createadsconversionrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.CreateAdsConversionResponse](../../pkg/models/operations/createadsconversionresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreateAdsConversionevent

Creates a AdsConversionevent. Provide the unified AdsConversionevent fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsConversionevent.

### Example Usage

<!-- UsageSnippet language="go" operationID="createAdsConversionevent" method="post" path="/ads/{connection_id}/conversionevent" example="ads_conversionevent" -->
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

    res, err := s.Ads.CreateAdsConversionevent(ctx, operations.CreateAdsConversioneventRequest{
        AdsConversionevent: shared.AdsConversionevent{
            AdUserDataConsent: shared.AdsConversioneventAdUserDataConsentGranted.ToPointer(),
            Category: shared.AdsConversioneventCategoryPurchase.ToPointer(),
            ClickIdentifier: unifiedgosdk.Pointer("zP0SnlEAm31SxzqDwKN64seOZNbVauqmHxJ92aed"),
            ClickIdentifierType: shared.ClickIdentifierTypeGclid.ToPointer(),
            CreatedAt: types.MustNewTimeFromString("2022-10-25T23:05:38.574Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            Emails: []string{
                "Giuseppe71@gmail.com",
            },
            EventIdentifier: unifiedgosdk.Pointer("43af85e4-db0e-4351-968f-8df92f480f7e"),
            ID: unifiedgosdk.Pointer("9de34393-ce21-41c4-983f-ac8318f9b485"),
            Items: []shared.AdsConversioneventItem{
                shared.AdsConversioneventItem{
                    Identifier: "uVc1e9Ay",
                    PriceAmount: unifiedgosdk.Pointer[float64](59.20555452397093),
                    Quantity: unifiedgosdk.Pointer[float64](1.0),
                },
            },
            Metadata: []shared.AdsMetadata{},
            OccurredAt: types.MustNewTimeFromString("2022-10-25T23:05:38.574Z"),
            OrderIdentifier: unifiedgosdk.Pointer("mkjGTPiZL0HX"),
            Source: shared.SourceWebsite.ToPointer(),
            SourceURL: unifiedgosdk.Pointer("https://circular-mixture.name/"),
            Type: shared.AdsConversioneventTypeConversion.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-10-19T21:23:25.175Z"),
            UserAgent: unifiedgosdk.Pointer("Mozilla/5.0 (compatible; MSIE 8.0; Windows NT 5.1; Trident/4.0)"),
            ValueAmount: unifiedgosdk.Pointer[float64](23.588218060322106),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsConversionevent != nil {
        switch res.AdsConversionevent.Mapped.Type {
            case shared.AdsConversioneventMappedTypeMapOfAny:
                // res.AdsConversionevent.Mapped.MapOfAny is populated
            case shared.AdsConversioneventMappedTypeStr:
                // res.AdsConversionevent.Mapped.Str is populated
            case shared.AdsConversioneventMappedTypeNumber:
                // res.AdsConversionevent.Mapped.Number is populated
            case shared.AdsConversioneventMappedTypeBoolean:
                // res.AdsConversionevent.Mapped.Boolean is populated
            case shared.AdsConversioneventMappedTypeArrayOfAdsConversionevent5:
                // res.AdsConversionevent.Mapped.ArrayOfAdsConversionevent5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                    | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                                        | :heavy_check_mark:                                                                                           | The context to use for the request.                                                                          |
| `request`                                                                                                    | [operations.CreateAdsConversioneventRequest](../../pkg/models/operations/createadsconversioneventrequest.md) | :heavy_check_mark:                                                                                           | The request object to use for the request.                                                                   |
| `opts`                                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                                 | :heavy_minus_sign:                                                                                           | The options for this request.                                                                                |

### Response

**[*operations.CreateAdsConversioneventResponse](../../pkg/models/operations/createadsconversioneventresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreateAdsCreative

Creates a AdsCreative. Provide the unified AdsCreative fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsCreative.

### Example Usage

<!-- UsageSnippet language="go" operationID="createAdsCreative" method="post" path="/ads/{connection_id}/creative" example="ads_creative" -->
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

    res, err := s.Ads.CreateAdsCreative(ctx, operations.CreateAdsCreativeRequest{
        AdsCreative: shared.AdsCreative{
            CreatedAt: types.MustNewTimeFromString("2020-02-17T11:24:51.093Z"),
            ID: unifiedgosdk.Pointer("38e5e0a1-fede-4ab6-b1fd-6fd894993053"),
            Labels: []string{
                "ventosus",
                "in",
                "delego",
            },
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Sauer, Stiedemann and Bauch"),
            Status: shared.AdsCreativeStatusPaused.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2021-07-11T04:12:53.642Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsCreative != nil {
        switch res.AdsCreative.Mapped.Type {
            case shared.AdsCreativeMappedTypeMapOfAny:
                // res.AdsCreative.Mapped.MapOfAny is populated
            case shared.AdsCreativeMappedTypeStr:
                // res.AdsCreative.Mapped.Str is populated
            case shared.AdsCreativeMappedTypeNumber:
                // res.AdsCreative.Mapped.Number is populated
            case shared.AdsCreativeMappedTypeBoolean:
                // res.AdsCreative.Mapped.Boolean is populated
            case shared.AdsCreativeMappedTypeArrayOfAdsCreative5:
                // res.AdsCreative.Mapped.ArrayOfAdsCreative5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.CreateAdsCreativeRequest](../../pkg/models/operations/createadscreativerequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.CreateAdsCreativeResponse](../../pkg/models/operations/createadscreativeresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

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

    res, err := s.Ads.CreateAdsGroup(ctx, operations.CreateAdsGroupRequest{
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

## CreateAdsInsertionorder

Creates a AdsInsertionorder. Provide the unified AdsInsertionorder fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsInsertionorder.

### Example Usage

<!-- UsageSnippet language="go" operationID="createAdsInsertionorder" method="post" path="/ads/{connection_id}/insertionorder" example="ads_insertionorder" -->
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

    res, err := s.Ads.CreateAdsInsertionorder(ctx, operations.CreateAdsInsertionorderRequest{
        AdsInsertionorder: shared.AdsInsertionorder{
            CreatedAt: types.MustNewTimeFromString("2021-04-10T06:57:36.611Z"),
            ID: unifiedgosdk.Pointer("11421e81-87fd-4039-b262-a174d771d93d"),
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Barton, Gorczany and Marks"),
            Status: shared.AdsInsertionorderStatusUnspecified.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2021-04-29T10:18:05.162Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsInsertionorder != nil {
        switch res.AdsInsertionorder.Mapped.Type {
            case shared.AdsInsertionorderMappedTypeMapOfAny:
                // res.AdsInsertionorder.Mapped.MapOfAny is populated
            case shared.AdsInsertionorderMappedTypeStr:
                // res.AdsInsertionorder.Mapped.Str is populated
            case shared.AdsInsertionorderMappedTypeNumber:
                // res.AdsInsertionorder.Mapped.Number is populated
            case shared.AdsInsertionorderMappedTypeBoolean:
                // res.AdsInsertionorder.Mapped.Boolean is populated
            case shared.AdsInsertionorderMappedTypeArrayOfAdsInsertionorder5:
                // res.AdsInsertionorder.Mapped.ArrayOfAdsInsertionorder5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                      | :heavy_check_mark:                                                                                         | The context to use for the request.                                                                        |
| `request`                                                                                                  | [operations.CreateAdsInsertionorderRequest](../../pkg/models/operations/createadsinsertionorderrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.CreateAdsInsertionorderResponse](../../pkg/models/operations/createadsinsertionorderresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreateAdsKeyword

Creates a AdsKeyword. Provide the unified AdsKeyword fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsKeyword.

### Example Usage

<!-- UsageSnippet language="go" operationID="createAdsKeyword" method="post" path="/ads/{connection_id}/keyword" example="ads_keyword" -->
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

    res, err := s.Ads.CreateAdsKeyword(ctx, operations.CreateAdsKeywordRequest{
        AdsKeyword: shared.AdsKeyword{
            ApprovalStatus: shared.AdsKeywordApprovalStatusApprovedLimited.ToPointer(),
            BidAmount: unifiedgosdk.Pointer[float64](1.4326869390904902),
            CreatedAt: types.MustNewTimeFromString("2019-02-09T06:31:13.682Z"),
            FinalURL: unifiedgosdk.Pointer("https://focused-utilization.info/"),
            ID: unifiedgosdk.Pointer("33da0312-db5b-47cc-9112-15467b885929"),
            IsNegative: unifiedgosdk.Pointer(false),
            MatchType: shared.AdsKeywordMatchTypePhrase.ToPointer(),
            Metadata: []shared.AdsMetadata{},
            QualityScore: unifiedgosdk.Pointer[float64](10.0),
            Status: shared.AdsKeywordStatusPaused.ToPointer(),
            Text: "trail running shoes",
            UpdatedAt: types.MustNewTimeFromString("2020-12-18T18:02:52.251Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsKeyword != nil {
        switch res.AdsKeyword.Mapped.Type {
            case shared.AdsKeywordMappedTypeMapOfAny:
                // res.AdsKeyword.Mapped.MapOfAny is populated
            case shared.AdsKeywordMappedTypeStr:
                // res.AdsKeyword.Mapped.Str is populated
            case shared.AdsKeywordMappedTypeNumber:
                // res.AdsKeyword.Mapped.Number is populated
            case shared.AdsKeywordMappedTypeBoolean:
                // res.AdsKeyword.Mapped.Boolean is populated
            case shared.AdsKeywordMappedTypeArrayOfAdsKeyword5:
                // res.AdsKeyword.Mapped.ArrayOfAdsKeyword5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.CreateAdsKeywordRequest](../../pkg/models/operations/createadskeywordrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.CreateAdsKeywordResponse](../../pkg/models/operations/createadskeywordresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreateAdsOrganization

Creates a AdsOrganization. Provide the unified AdsOrganization fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsOrganization.

### Example Usage

<!-- UsageSnippet language="go" operationID="createAdsOrganization" method="post" path="/ads/{connection_id}/organization" example="ads_organization" -->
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

    res, err := s.Ads.CreateAdsOrganization(ctx, operations.CreateAdsOrganizationRequest{
        AdsOrganization: shared.AdsOrganization{
            AccountNumber: unifiedgosdk.Pointer("TgWQyrQXzW"),
            CreatedAt: types.MustNewTimeFromString("2020-07-23T21:47:11.440Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            ID: unifiedgosdk.Pointer("fa0ce90b-4b79-443e-852c-6b146c54094c"),
            Managers: []shared.AdsManager{},
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Ullrich, Collier and Metz"),
            Status: shared.AdsOrganizationStatusProcessing.ToPointer(),
            Timezone: unifiedgosdk.Pointer("Pacific/Kanton"),
            UpdatedAt: types.MustNewTimeFromString("2026-05-28T01:26:58.051Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsOrganization != nil {
        switch res.AdsOrganization.Mapped.Type {
            case shared.AdsOrganizationMappedTypeMapOfAny:
                // res.AdsOrganization.Mapped.MapOfAny is populated
            case shared.AdsOrganizationMappedTypeStr:
                // res.AdsOrganization.Mapped.Str is populated
            case shared.AdsOrganizationMappedTypeNumber:
                // res.AdsOrganization.Mapped.Number is populated
            case shared.AdsOrganizationMappedTypeBoolean:
                // res.AdsOrganization.Mapped.Boolean is populated
            case shared.AdsOrganizationMappedTypeArrayOfAdsOrganization5:
                // res.AdsOrganization.Mapped.ArrayOfAdsOrganization5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.CreateAdsOrganizationRequest](../../pkg/models/operations/createadsorganizationrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.CreateAdsOrganizationResponse](../../pkg/models/operations/createadsorganizationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetAdsAd

Retrieves a single AdsAd by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getAdsAd" method="get" path="/ads/{connection_id}/ad/{id}" -->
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

    res, err := s.Ads.GetAdsAd(ctx, operations.GetAdsAdRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsAd != nil {
        switch res.AdsAd.Mapped.Type {
            case shared.AdsAdMappedTypeMapOfAny:
                // res.AdsAd.Mapped.MapOfAny is populated
            case shared.AdsAdMappedTypeStr:
                // res.AdsAd.Mapped.Str is populated
            case shared.AdsAdMappedTypeNumber:
                // res.AdsAd.Mapped.Number is populated
            case shared.AdsAdMappedTypeBoolean:
                // res.AdsAd.Mapped.Boolean is populated
            case shared.AdsAdMappedTypeArrayOfAdsAd5:
                // res.AdsAd.Mapped.ArrayOfAdsAd5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                    | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `ctx`                                                                        | [context.Context](https://pkg.go.dev/context#Context)                        | :heavy_check_mark:                                                           | The context to use for the request.                                          |
| `request`                                                                    | [operations.GetAdsAdRequest](../../pkg/models/operations/getadsadrequest.md) | :heavy_check_mark:                                                           | The request object to use for the request.                                   |
| `opts`                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                 | :heavy_minus_sign:                                                           | The options for this request.                                                |

### Response

**[*operations.GetAdsAdResponse](../../pkg/models/operations/getadsadresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetAdsAsset

Retrieves a single AdsAsset by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getAdsAsset" method="get" path="/ads/{connection_id}/asset/{id}" -->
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

    res, err := s.Ads.GetAdsAsset(ctx, operations.GetAdsAssetRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsAsset != nil {
        switch res.AdsAsset.Mapped.Type {
            case shared.AdsAssetMappedTypeMapOfAny:
                // res.AdsAsset.Mapped.MapOfAny is populated
            case shared.AdsAssetMappedTypeStr:
                // res.AdsAsset.Mapped.Str is populated
            case shared.AdsAssetMappedTypeNumber:
                // res.AdsAsset.Mapped.Number is populated
            case shared.AdsAssetMappedTypeBoolean:
                // res.AdsAsset.Mapped.Boolean is populated
            case shared.AdsAssetMappedTypeArrayOfAdsAsset5:
                // res.AdsAsset.Mapped.ArrayOfAdsAsset5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `ctx`                                                                              | [context.Context](https://pkg.go.dev/context#Context)                              | :heavy_check_mark:                                                                 | The context to use for the request.                                                |
| `request`                                                                          | [operations.GetAdsAssetRequest](../../pkg/models/operations/getadsassetrequest.md) | :heavy_check_mark:                                                                 | The request object to use for the request.                                         |
| `opts`                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                       | :heavy_minus_sign:                                                                 | The options for this request.                                                      |

### Response

**[*operations.GetAdsAssetResponse](../../pkg/models/operations/getadsassetresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetAdsAudience

Retrieves a single AdsAudience by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getAdsAudience" method="get" path="/ads/{connection_id}/audience/{id}" -->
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

    res, err := s.Ads.GetAdsAudience(ctx, operations.GetAdsAudienceRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsAudience != nil {
        switch res.AdsAudience.Mapped.Type {
            case shared.AdsAudienceMappedTypeMapOfAny:
                // res.AdsAudience.Mapped.MapOfAny is populated
            case shared.AdsAudienceMappedTypeStr:
                // res.AdsAudience.Mapped.Str is populated
            case shared.AdsAudienceMappedTypeNumber:
                // res.AdsAudience.Mapped.Number is populated
            case shared.AdsAudienceMappedTypeBoolean:
                // res.AdsAudience.Mapped.Boolean is populated
            case shared.AdsAudienceMappedTypeArrayOfAdsAudience5:
                // res.AdsAudience.Mapped.ArrayOfAdsAudience5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.GetAdsAudienceRequest](../../pkg/models/operations/getadsaudiencerequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.GetAdsAudienceResponse](../../pkg/models/operations/getadsaudienceresponse.md), error**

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

    res, err := s.Ads.GetAdsCampaign(ctx, operations.GetAdsCampaignRequest{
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

## GetAdsConversion

Retrieves a single AdsConversion by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getAdsConversion" method="get" path="/ads/{connection_id}/conversion/{id}" -->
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

    res, err := s.Ads.GetAdsConversion(ctx, operations.GetAdsConversionRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsConversion != nil {
        switch res.AdsConversion.Mapped.Type {
            case shared.AdsConversionMappedTypeMapOfAny:
                // res.AdsConversion.Mapped.MapOfAny is populated
            case shared.AdsConversionMappedTypeStr:
                // res.AdsConversion.Mapped.Str is populated
            case shared.AdsConversionMappedTypeNumber:
                // res.AdsConversion.Mapped.Number is populated
            case shared.AdsConversionMappedTypeBoolean:
                // res.AdsConversion.Mapped.Boolean is populated
            case shared.AdsConversionMappedTypeArrayOfAdsConversion5:
                // res.AdsConversion.Mapped.ArrayOfAdsConversion5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.GetAdsConversionRequest](../../pkg/models/operations/getadsconversionrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.GetAdsConversionResponse](../../pkg/models/operations/getadsconversionresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetAdsCreative

Retrieves a single AdsCreative by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getAdsCreative" method="get" path="/ads/{connection_id}/creative/{id}" -->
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

    res, err := s.Ads.GetAdsCreative(ctx, operations.GetAdsCreativeRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsCreative != nil {
        switch res.AdsCreative.Mapped.Type {
            case shared.AdsCreativeMappedTypeMapOfAny:
                // res.AdsCreative.Mapped.MapOfAny is populated
            case shared.AdsCreativeMappedTypeStr:
                // res.AdsCreative.Mapped.Str is populated
            case shared.AdsCreativeMappedTypeNumber:
                // res.AdsCreative.Mapped.Number is populated
            case shared.AdsCreativeMappedTypeBoolean:
                // res.AdsCreative.Mapped.Boolean is populated
            case shared.AdsCreativeMappedTypeArrayOfAdsCreative5:
                // res.AdsCreative.Mapped.ArrayOfAdsCreative5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.GetAdsCreativeRequest](../../pkg/models/operations/getadscreativerequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.GetAdsCreativeResponse](../../pkg/models/operations/getadscreativeresponse.md), error**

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

    res, err := s.Ads.GetAdsGroup(ctx, operations.GetAdsGroupRequest{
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

## GetAdsInsertionorder

Retrieves a single AdsInsertionorder by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getAdsInsertionorder" method="get" path="/ads/{connection_id}/insertionorder/{id}" -->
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

    res, err := s.Ads.GetAdsInsertionorder(ctx, operations.GetAdsInsertionorderRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsInsertionorder != nil {
        switch res.AdsInsertionorder.Mapped.Type {
            case shared.AdsInsertionorderMappedTypeMapOfAny:
                // res.AdsInsertionorder.Mapped.MapOfAny is populated
            case shared.AdsInsertionorderMappedTypeStr:
                // res.AdsInsertionorder.Mapped.Str is populated
            case shared.AdsInsertionorderMappedTypeNumber:
                // res.AdsInsertionorder.Mapped.Number is populated
            case shared.AdsInsertionorderMappedTypeBoolean:
                // res.AdsInsertionorder.Mapped.Boolean is populated
            case shared.AdsInsertionorderMappedTypeArrayOfAdsInsertionorder5:
                // res.AdsInsertionorder.Mapped.ArrayOfAdsInsertionorder5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.GetAdsInsertionorderRequest](../../pkg/models/operations/getadsinsertionorderrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.GetAdsInsertionorderResponse](../../pkg/models/operations/getadsinsertionorderresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetAdsInventory

Retrieves a single AdsInventory by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getAdsInventory" method="get" path="/ads/{connection_id}/inventory/{id}" -->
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

    res, err := s.Ads.GetAdsInventory(ctx, operations.GetAdsInventoryRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsInventory != nil {
        switch res.AdsInventory.Mapped.Type {
            case shared.AdsInventoryMappedTypeMapOfAny:
                // res.AdsInventory.Mapped.MapOfAny is populated
            case shared.AdsInventoryMappedTypeStr:
                // res.AdsInventory.Mapped.Str is populated
            case shared.AdsInventoryMappedTypeNumber:
                // res.AdsInventory.Mapped.Number is populated
            case shared.AdsInventoryMappedTypeBoolean:
                // res.AdsInventory.Mapped.Boolean is populated
            case shared.AdsInventoryMappedTypeArrayOfAdsInventory5:
                // res.AdsInventory.Mapped.ArrayOfAdsInventory5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.GetAdsInventoryRequest](../../pkg/models/operations/getadsinventoryrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.GetAdsInventoryResponse](../../pkg/models/operations/getadsinventoryresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetAdsKeyword

Retrieves a single AdsKeyword by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getAdsKeyword" method="get" path="/ads/{connection_id}/keyword/{id}" -->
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

    res, err := s.Ads.GetAdsKeyword(ctx, operations.GetAdsKeywordRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsKeyword != nil {
        switch res.AdsKeyword.Mapped.Type {
            case shared.AdsKeywordMappedTypeMapOfAny:
                // res.AdsKeyword.Mapped.MapOfAny is populated
            case shared.AdsKeywordMappedTypeStr:
                // res.AdsKeyword.Mapped.Str is populated
            case shared.AdsKeywordMappedTypeNumber:
                // res.AdsKeyword.Mapped.Number is populated
            case shared.AdsKeywordMappedTypeBoolean:
                // res.AdsKeyword.Mapped.Boolean is populated
            case shared.AdsKeywordMappedTypeArrayOfAdsKeyword5:
                // res.AdsKeyword.Mapped.ArrayOfAdsKeyword5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `ctx`                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                  | :heavy_check_mark:                                                                     | The context to use for the request.                                                    |
| `request`                                                                              | [operations.GetAdsKeywordRequest](../../pkg/models/operations/getadskeywordrequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `opts`                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                           | :heavy_minus_sign:                                                                     | The options for this request.                                                          |

### Response

**[*operations.GetAdsKeywordResponse](../../pkg/models/operations/getadskeywordresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetAdsOrganization

Retrieves a single AdsOrganization by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getAdsOrganization" method="get" path="/ads/{connection_id}/organization/{id}" -->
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

    res, err := s.Ads.GetAdsOrganization(ctx, operations.GetAdsOrganizationRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsOrganization != nil {
        switch res.AdsOrganization.Mapped.Type {
            case shared.AdsOrganizationMappedTypeMapOfAny:
                // res.AdsOrganization.Mapped.MapOfAny is populated
            case shared.AdsOrganizationMappedTypeStr:
                // res.AdsOrganization.Mapped.Str is populated
            case shared.AdsOrganizationMappedTypeNumber:
                // res.AdsOrganization.Mapped.Number is populated
            case shared.AdsOrganizationMappedTypeBoolean:
                // res.AdsOrganization.Mapped.Boolean is populated
            case shared.AdsOrganizationMappedTypeArrayOfAdsOrganization5:
                // res.AdsOrganization.Mapped.ArrayOfAdsOrganization5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.GetAdsOrganizationRequest](../../pkg/models/operations/getadsorganizationrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.GetAdsOrganizationResponse](../../pkg/models/operations/getadsorganizationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetAdsPromoted

Retrieves a single AdsPromoted by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getAdsPromoted" method="get" path="/ads/{connection_id}/promoted/{id}" -->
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

    res, err := s.Ads.GetAdsPromoted(ctx, operations.GetAdsPromotedRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsPromoted != nil {
        switch res.AdsPromoted.Mapped.Type {
            case shared.AdsPromotedMappedTypeMapOfAny:
                // res.AdsPromoted.Mapped.MapOfAny is populated
            case shared.AdsPromotedMappedTypeStr:
                // res.AdsPromoted.Mapped.Str is populated
            case shared.AdsPromotedMappedTypeNumber:
                // res.AdsPromoted.Mapped.Number is populated
            case shared.AdsPromotedMappedTypeBoolean:
                // res.AdsPromoted.Mapped.Boolean is populated
            case shared.AdsPromotedMappedTypeArrayOfAdsPromoted5:
                // res.AdsPromoted.Mapped.ArrayOfAdsPromoted5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.GetAdsPromotedRequest](../../pkg/models/operations/getadspromotedrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.GetAdsPromotedResponse](../../pkg/models/operations/getadspromotedresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetAdsTarget

Retrieves a single AdsTarget by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getAdsTarget" method="get" path="/ads/{connection_id}/target/{id}" -->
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

    res, err := s.Ads.GetAdsTarget(ctx, operations.GetAdsTargetRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsTarget != nil {
        switch res.AdsTarget.Mapped.Type {
            case shared.AdsTargetMappedTypeMapOfAny:
                // res.AdsTarget.Mapped.MapOfAny is populated
            case shared.AdsTargetMappedTypeStr:
                // res.AdsTarget.Mapped.Str is populated
            case shared.AdsTargetMappedTypeNumber:
                // res.AdsTarget.Mapped.Number is populated
            case shared.AdsTargetMappedTypeBoolean:
                // res.AdsTarget.Mapped.Boolean is populated
            case shared.AdsTargetMappedTypeArrayOfAdsTarget5:
                // res.AdsTarget.Mapped.ArrayOfAdsTarget5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                            | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `ctx`                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                | :heavy_check_mark:                                                                   | The context to use for the request.                                                  |
| `request`                                                                            | [operations.GetAdsTargetRequest](../../pkg/models/operations/getadstargetrequest.md) | :heavy_check_mark:                                                                   | The request object to use for the request.                                           |
| `opts`                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                         | :heavy_minus_sign:                                                                   | The options for this request.                                                        |

### Response

**[*operations.GetAdsTargetResponse](../../pkg/models/operations/getadstargetresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListAdsAds

Returns a list of AdsAds. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listAdsAds" method="get" path="/ads/{connection_id}/ad" -->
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

    res, err := s.Ads.ListAdsAds(ctx, operations.ListAdsAdsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsAds != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                        | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `ctx`                                                                            | [context.Context](https://pkg.go.dev/context#Context)                            | :heavy_check_mark:                                                               | The context to use for the request.                                              |
| `request`                                                                        | [operations.ListAdsAdsRequest](../../pkg/models/operations/listadsadsrequest.md) | :heavy_check_mark:                                                               | The request object to use for the request.                                       |
| `opts`                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                     | :heavy_minus_sign:                                                               | The options for this request.                                                    |

### Response

**[*operations.ListAdsAdsResponse](../../pkg/models/operations/listadsadsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListAdsAssets

Returns a list of AdsAssets. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listAdsAssets" method="get" path="/ads/{connection_id}/asset" -->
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

    res, err := s.Ads.ListAdsAssets(ctx, operations.ListAdsAssetsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsAssets != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `ctx`                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                  | :heavy_check_mark:                                                                     | The context to use for the request.                                                    |
| `request`                                                                              | [operations.ListAdsAssetsRequest](../../pkg/models/operations/listadsassetsrequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `opts`                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                           | :heavy_minus_sign:                                                                     | The options for this request.                                                          |

### Response

**[*operations.ListAdsAssetsResponse](../../pkg/models/operations/listadsassetsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListAdsAudiences

Returns a list of AdsAudiences. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listAdsAudiences" method="get" path="/ads/{connection_id}/audience" -->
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

    res, err := s.Ads.ListAdsAudiences(ctx, operations.ListAdsAudiencesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsAudiences != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.ListAdsAudiencesRequest](../../pkg/models/operations/listadsaudiencesrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.ListAdsAudiencesResponse](../../pkg/models/operations/listadsaudiencesresponse.md), error**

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

    res, err := s.Ads.ListAdsCampaigns(ctx, operations.ListAdsCampaignsRequest{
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

## ListAdsConversions

Returns a list of AdsConversions. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listAdsConversions" method="get" path="/ads/{connection_id}/conversion" -->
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

    res, err := s.Ads.ListAdsConversions(ctx, operations.ListAdsConversionsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsConversions != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.ListAdsConversionsRequest](../../pkg/models/operations/listadsconversionsrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.ListAdsConversionsResponse](../../pkg/models/operations/listadsconversionsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListAdsCreatives

Returns a list of AdsCreatives. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listAdsCreatives" method="get" path="/ads/{connection_id}/creative" -->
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

    res, err := s.Ads.ListAdsCreatives(ctx, operations.ListAdsCreativesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsCreatives != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.ListAdsCreativesRequest](../../pkg/models/operations/listadscreativesrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.ListAdsCreativesResponse](../../pkg/models/operations/listadscreativesresponse.md), error**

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

    res, err := s.Ads.ListAdsGroups(ctx, operations.ListAdsGroupsRequest{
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

## ListAdsInsertionorders

Returns a list of AdsInsertionorders. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listAdsInsertionorders" method="get" path="/ads/{connection_id}/insertionorder" -->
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

    res, err := s.Ads.ListAdsInsertionorders(ctx, operations.ListAdsInsertionordersRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsInsertionorders != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.ListAdsInsertionordersRequest](../../pkg/models/operations/listadsinsertionordersrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.ListAdsInsertionordersResponse](../../pkg/models/operations/listadsinsertionordersresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListAdsInventories

Returns a list of AdsInventories. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listAdsInventories" method="get" path="/ads/{connection_id}/inventory" -->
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

    res, err := s.Ads.ListAdsInventories(ctx, operations.ListAdsInventoriesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsInventories != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.ListAdsInventoriesRequest](../../pkg/models/operations/listadsinventoriesrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.ListAdsInventoriesResponse](../../pkg/models/operations/listadsinventoriesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListAdsKeywords

Returns a list of AdsKeywords. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listAdsKeywords" method="get" path="/ads/{connection_id}/keyword" -->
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

    res, err := s.Ads.ListAdsKeywords(ctx, operations.ListAdsKeywordsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsKeywords != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.ListAdsKeywordsRequest](../../pkg/models/operations/listadskeywordsrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.ListAdsKeywordsResponse](../../pkg/models/operations/listadskeywordsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListAdsOrganizations

Returns a list of AdsOrganizations. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listAdsOrganizations" method="get" path="/ads/{connection_id}/organization" -->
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

    res, err := s.Ads.ListAdsOrganizations(ctx, operations.ListAdsOrganizationsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsOrganizations != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.ListAdsOrganizationsRequest](../../pkg/models/operations/listadsorganizationsrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.ListAdsOrganizationsResponse](../../pkg/models/operations/listadsorganizationsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListAdsPromoteds

Returns a list of AdsPromoteds. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listAdsPromoteds" method="get" path="/ads/{connection_id}/promoted" -->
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

    res, err := s.Ads.ListAdsPromoteds(ctx, operations.ListAdsPromotedsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsPromoteds != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.ListAdsPromotedsRequest](../../pkg/models/operations/listadspromotedsrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.ListAdsPromotedsResponse](../../pkg/models/operations/listadspromotedsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListAdsReports

Returns a list of AdsReports. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listAdsReports" method="get" path="/ads/{connection_id}/report" -->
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

    res, err := s.Ads.ListAdsReports(ctx, operations.ListAdsReportsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsReports != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.ListAdsReportsRequest](../../pkg/models/operations/listadsreportsrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.ListAdsReportsResponse](../../pkg/models/operations/listadsreportsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListAdsTargets

Returns a list of AdsTargets. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listAdsTargets" method="get" path="/ads/{connection_id}/target" -->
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

    res, err := s.Ads.ListAdsTargets(ctx, operations.ListAdsTargetsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsTargets != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.ListAdsTargetsRequest](../../pkg/models/operations/listadstargetsrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.ListAdsTargetsResponse](../../pkg/models/operations/listadstargetsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchAdsAd

Updates the AdsAd identified by `id`. Provide the unified AdsAd fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchAdsAd" method="patch" path="/ads/{connection_id}/ad/{id}" example="ads_ad" -->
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

    res, err := s.Ads.PatchAdsAd(ctx, operations.PatchAdsAdRequest{
        AdsAd: shared.AdsAd{
            AdCopy: unifiedgosdk.Pointer("Unde ultio vilicus auditor capio reiciendis adsum paulatim admoveo. Collum accommodo adficio capto sed accedo vespillo carpo dolor decet. Comptus tenuis torqueo cum tergeo comedo colo adeo."),
            AdType: shared.AdTypeSocial.ToPointer(),
            AdvertiserName: unifiedgosdk.Pointer("Johnson, Dach and Gerlach"),
            CreatedAt: types.MustNewTimeFromString("2022-11-08T03:38:20.978Z"),
            CreativeAssetURL: unifiedgosdk.Pointer("https://picsum.photos/seed/RjqoANMizQ/2569/2440"),
            Description: unifiedgosdk.Pointer("Adulescens cursim clam vorago fugiat amitto tardus bibo."),
            EffectiveStatus: shared.EffectiveStatusRemoved.ToPointer(),
            FinalURL: unifiedgosdk.Pointer("https://tight-horde.biz"),
            ID: unifiedgosdk.Pointer("936dfce1-fa8b-4651-9539-35ec1c91f779"),
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Rau, Runolfsson and Leannon"),
            Status: shared.AdsAdStatusArchived.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-07-15T10:28:27.766Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsAd != nil {
        switch res.AdsAd.Mapped.Type {
            case shared.AdsAdMappedTypeMapOfAny:
                // res.AdsAd.Mapped.MapOfAny is populated
            case shared.AdsAdMappedTypeStr:
                // res.AdsAd.Mapped.Str is populated
            case shared.AdsAdMappedTypeNumber:
                // res.AdsAd.Mapped.Number is populated
            case shared.AdsAdMappedTypeBoolean:
                // res.AdsAd.Mapped.Boolean is populated
            case shared.AdsAdMappedTypeArrayOfAdsAd5:
                // res.AdsAd.Mapped.ArrayOfAdsAd5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                        | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `ctx`                                                                            | [context.Context](https://pkg.go.dev/context#Context)                            | :heavy_check_mark:                                                               | The context to use for the request.                                              |
| `request`                                                                        | [operations.PatchAdsAdRequest](../../pkg/models/operations/patchadsadrequest.md) | :heavy_check_mark:                                                               | The request object to use for the request.                                       |
| `opts`                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                     | :heavy_minus_sign:                                                               | The options for this request.                                                    |

### Response

**[*operations.PatchAdsAdResponse](../../pkg/models/operations/patchadsadresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchAdsAsset

Updates the AdsAsset identified by `id`. Provide the unified AdsAsset fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchAdsAsset" method="patch" path="/ads/{connection_id}/asset/{id}" example="ads_asset" -->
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

    res, err := s.Ads.PatchAdsAsset(ctx, operations.PatchAdsAssetRequest{
        AdsAsset: shared.AdsAsset{
            CreatedAt: types.MustNewTimeFromString("2020-03-27T20:14:38.603Z"),
            Descriptions: []string{
                "incidunt terga nobis",
                "talus coma alienus",
            },
            FinalURL: unifiedgosdk.Pointer("https://distant-rosemary.org/"),
            ID: unifiedgosdk.Pointer("886bd4df-7af1-4a1b-942c-ec089b65d23f"),
            IsOrganizationLevel: unifiedgosdk.Pointer(false),
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Gibson and Sons"),
            Text: unifiedgosdk.Pointer("Shop now"),
            Type: shared.AdsAssetTypeSitelink.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2020-07-11T20:11:04.842Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsAsset != nil {
        switch res.AdsAsset.Mapped.Type {
            case shared.AdsAssetMappedTypeMapOfAny:
                // res.AdsAsset.Mapped.MapOfAny is populated
            case shared.AdsAssetMappedTypeStr:
                // res.AdsAsset.Mapped.Str is populated
            case shared.AdsAssetMappedTypeNumber:
                // res.AdsAsset.Mapped.Number is populated
            case shared.AdsAssetMappedTypeBoolean:
                // res.AdsAsset.Mapped.Boolean is populated
            case shared.AdsAssetMappedTypeArrayOfAdsAsset5:
                // res.AdsAsset.Mapped.ArrayOfAdsAsset5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `ctx`                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                  | :heavy_check_mark:                                                                     | The context to use for the request.                                                    |
| `request`                                                                              | [operations.PatchAdsAssetRequest](../../pkg/models/operations/patchadsassetrequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `opts`                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                           | :heavy_minus_sign:                                                                     | The options for this request.                                                          |

### Response

**[*operations.PatchAdsAssetResponse](../../pkg/models/operations/patchadsassetresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchAdsAudience

Updates the AdsAudience identified by `id`. Provide the unified AdsAudience fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchAdsAudience" method="patch" path="/ads/{connection_id}/audience/{id}" example="ads_audience" -->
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

    res, err := s.Ads.PatchAdsAudience(ctx, operations.PatchAdsAudienceRequest{
        AdsAudience: shared.AdsAudience{
            CreatedAt: types.MustNewTimeFromString("2023-11-10T10:18:59.315Z"),
            ID: unifiedgosdk.Pointer("30c22538-8d19-4726-8aaf-fccdb8bdc5d2"),
            IsReadOnly: unifiedgosdk.Pointer(false),
            MatchRatePercent: unifiedgosdk.Pointer[float64](32.0),
            MembershipDurationDays: unifiedgosdk.Pointer[float64](30.0),
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Customers"),
            Size: unifiedgosdk.Pointer[float64](352652.0),
            Status: shared.AdsAudienceStatusActive.ToPointer(),
            Type: shared.AdsAudienceTypeLookalike.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-09-22T19:38:20.347Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsAudience != nil {
        switch res.AdsAudience.Mapped.Type {
            case shared.AdsAudienceMappedTypeMapOfAny:
                // res.AdsAudience.Mapped.MapOfAny is populated
            case shared.AdsAudienceMappedTypeStr:
                // res.AdsAudience.Mapped.Str is populated
            case shared.AdsAudienceMappedTypeNumber:
                // res.AdsAudience.Mapped.Number is populated
            case shared.AdsAudienceMappedTypeBoolean:
                // res.AdsAudience.Mapped.Boolean is populated
            case shared.AdsAudienceMappedTypeArrayOfAdsAudience5:
                // res.AdsAudience.Mapped.ArrayOfAdsAudience5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.PatchAdsAudienceRequest](../../pkg/models/operations/patchadsaudiencerequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.PatchAdsAudienceResponse](../../pkg/models/operations/patchadsaudienceresponse.md), error**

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

    res, err := s.Ads.PatchAdsCampaign(ctx, operations.PatchAdsCampaignRequest{
        AdsCampaign: shared.AdsCampaign{
            BudgetAmount: unifiedgosdk.Pointer[float64](8743.179536121897),
            BudgetPeriod: shared.BudgetPeriodMonthly.ToPointer(),
            Category: unifiedgosdk.Pointer("CREDIT"),
            CreatedAt: types.MustNewTimeFromString("2022-05-21T08:51:41.868Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            EffectiveStatus: shared.AdsCampaignEffectiveStatusNotEligible.ToPointer(),
            EndAt: types.MustNewTimeFromString("2025-07-16T03:49:54.848Z"),
            ID: unifiedgosdk.Pointer("511ab419-ca22-4d68-b79e-62b024cae829"),
            Labels: []string{
                "adsuesco",
            },
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Davis-Ziemann - Gerhold"),
            StartAt: types.MustNewTimeFromString("2022-07-23T22:41:29.712Z"),
            Status: shared.AdsCampaignStatusProcessingFailed.ToPointer(),
            Targeting: &shared.PropertyAdsCampaignTargeting{},
            TotalSpendAmount: unifiedgosdk.Pointer[float64](2349.8642875347286),
            UpdatedAt: types.MustNewTimeFromString("2026-02-24T12:44:36.237Z"),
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

## PatchAdsConversion

Updates the AdsConversion identified by `id`. Provide the unified AdsConversion fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchAdsConversion" method="patch" path="/ads/{connection_id}/conversion/{id}" example="ads_conversion" -->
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

    res, err := s.Ads.PatchAdsConversion(ctx, operations.PatchAdsConversionRequest{
        AdsConversion: shared.AdsConversion{
            Category: shared.AdsConversionCategoryDownload.ToPointer(),
            CountType: shared.CountTypeOne.ToPointer(),
            CreatedAt: types.MustNewTimeFromString("2023-01-11T01:33:27.791Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            DefaultValueAmount: unifiedgosdk.Pointer[float64](61.52031909348443),
            ID: unifiedgosdk.Pointer("7770570e-07c6-4370-95b8-4a367b384166"),
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Phone call"),
            PostClickWindowDays: unifiedgosdk.Pointer[float64](30.0),
            PostViewWindowDays: unifiedgosdk.Pointer[float64](1.0),
            Status: shared.AdsConversionStatusActive.ToPointer(),
            Type: shared.AdsConversionTypeOther.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-10-31T10:21:14.996Z"),
            URLRules: []shared.AdsConversionURLRule{
                shared.AdsConversionURLRule{
                    MatchType: shared.MatchTypeContains,
                    Value: "thank-you",
                },
            },
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsConversion != nil {
        switch res.AdsConversion.Mapped.Type {
            case shared.AdsConversionMappedTypeMapOfAny:
                // res.AdsConversion.Mapped.MapOfAny is populated
            case shared.AdsConversionMappedTypeStr:
                // res.AdsConversion.Mapped.Str is populated
            case shared.AdsConversionMappedTypeNumber:
                // res.AdsConversion.Mapped.Number is populated
            case shared.AdsConversionMappedTypeBoolean:
                // res.AdsConversion.Mapped.Boolean is populated
            case shared.AdsConversionMappedTypeArrayOfAdsConversion5:
                // res.AdsConversion.Mapped.ArrayOfAdsConversion5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.PatchAdsConversionRequest](../../pkg/models/operations/patchadsconversionrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.PatchAdsConversionResponse](../../pkg/models/operations/patchadsconversionresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchAdsCreative

Updates the AdsCreative identified by `id`. Provide the unified AdsCreative fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchAdsCreative" method="patch" path="/ads/{connection_id}/creative/{id}" example="ads_creative" -->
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

    res, err := s.Ads.PatchAdsCreative(ctx, operations.PatchAdsCreativeRequest{
        AdsCreative: shared.AdsCreative{
            CreatedAt: types.MustNewTimeFromString("2020-02-17T11:24:51.093Z"),
            ID: unifiedgosdk.Pointer("141ce28c-2849-4c49-9285-d9f9edd96330"),
            Labels: []string{
                "ventosus",
                "in",
                "delego",
            },
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Sauer, Stiedemann and Bauch"),
            Status: shared.AdsCreativeStatusPaused.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2021-07-11T04:12:53.645Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsCreative != nil {
        switch res.AdsCreative.Mapped.Type {
            case shared.AdsCreativeMappedTypeMapOfAny:
                // res.AdsCreative.Mapped.MapOfAny is populated
            case shared.AdsCreativeMappedTypeStr:
                // res.AdsCreative.Mapped.Str is populated
            case shared.AdsCreativeMappedTypeNumber:
                // res.AdsCreative.Mapped.Number is populated
            case shared.AdsCreativeMappedTypeBoolean:
                // res.AdsCreative.Mapped.Boolean is populated
            case shared.AdsCreativeMappedTypeArrayOfAdsCreative5:
                // res.AdsCreative.Mapped.ArrayOfAdsCreative5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.PatchAdsCreativeRequest](../../pkg/models/operations/patchadscreativerequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.PatchAdsCreativeResponse](../../pkg/models/operations/patchadscreativeresponse.md), error**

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

    res, err := s.Ads.PatchAdsGroup(ctx, operations.PatchAdsGroupRequest{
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

## PatchAdsInsertionorder

Updates the AdsInsertionorder identified by `id`. Provide the unified AdsInsertionorder fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchAdsInsertionorder" method="patch" path="/ads/{connection_id}/insertionorder/{id}" example="ads_insertionorder" -->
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

    res, err := s.Ads.PatchAdsInsertionorder(ctx, operations.PatchAdsInsertionorderRequest{
        AdsInsertionorder: shared.AdsInsertionorder{
            CreatedAt: types.MustNewTimeFromString("2021-04-10T06:57:36.611Z"),
            ID: unifiedgosdk.Pointer("a9409e29-c4c3-4cf2-83a2-9bda54b7670a"),
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Barton, Gorczany and Marks"),
            Status: shared.AdsInsertionorderStatusUnspecified.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2021-04-29T10:18:05.163Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsInsertionorder != nil {
        switch res.AdsInsertionorder.Mapped.Type {
            case shared.AdsInsertionorderMappedTypeMapOfAny:
                // res.AdsInsertionorder.Mapped.MapOfAny is populated
            case shared.AdsInsertionorderMappedTypeStr:
                // res.AdsInsertionorder.Mapped.Str is populated
            case shared.AdsInsertionorderMappedTypeNumber:
                // res.AdsInsertionorder.Mapped.Number is populated
            case shared.AdsInsertionorderMappedTypeBoolean:
                // res.AdsInsertionorder.Mapped.Boolean is populated
            case shared.AdsInsertionorderMappedTypeArrayOfAdsInsertionorder5:
                // res.AdsInsertionorder.Mapped.ArrayOfAdsInsertionorder5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.PatchAdsInsertionorderRequest](../../pkg/models/operations/patchadsinsertionorderrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.PatchAdsInsertionorderResponse](../../pkg/models/operations/patchadsinsertionorderresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchAdsKeyword

Updates the AdsKeyword identified by `id`. Provide the unified AdsKeyword fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchAdsKeyword" method="patch" path="/ads/{connection_id}/keyword/{id}" example="ads_keyword" -->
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

    res, err := s.Ads.PatchAdsKeyword(ctx, operations.PatchAdsKeywordRequest{
        AdsKeywordPatch: shared.AdsKeywordPatch{
            ApprovalStatus: shared.AdsKeywordPatchApprovalStatusApprovedLimited.ToPointer(),
            BidAmount: unifiedgosdk.Pointer[float64](1.4326869390904902),
            CreatedAt: types.MustNewTimeFromString("2019-02-09T06:31:13.682Z"),
            FinalURL: unifiedgosdk.Pointer("https://focused-utilization.info/"),
            ID: unifiedgosdk.Pointer("0b1cd946-3a34-420c-b575-7d3f8583a04a"),
            IsNegative: unifiedgosdk.Pointer(false),
            MatchType: shared.AdsKeywordPatchMatchTypePhrase.ToPointer(),
            Metadata: []shared.AdsMetadata{},
            QualityScore: unifiedgosdk.Pointer[float64](10.0),
            Status: shared.AdsKeywordPatchStatusPaused.ToPointer(),
            Text: unifiedgosdk.Pointer("trail running shoes"),
            UpdatedAt: types.MustNewTimeFromString("2020-12-18T18:02:52.253Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsKeyword != nil {
        switch res.AdsKeyword.Mapped.Type {
            case shared.AdsKeywordMappedTypeMapOfAny:
                // res.AdsKeyword.Mapped.MapOfAny is populated
            case shared.AdsKeywordMappedTypeStr:
                // res.AdsKeyword.Mapped.Str is populated
            case shared.AdsKeywordMappedTypeNumber:
                // res.AdsKeyword.Mapped.Number is populated
            case shared.AdsKeywordMappedTypeBoolean:
                // res.AdsKeyword.Mapped.Boolean is populated
            case shared.AdsKeywordMappedTypeArrayOfAdsKeyword5:
                // res.AdsKeyword.Mapped.ArrayOfAdsKeyword5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.PatchAdsKeywordRequest](../../pkg/models/operations/patchadskeywordrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.PatchAdsKeywordResponse](../../pkg/models/operations/patchadskeywordresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchAdsOrganization

Updates the AdsOrganization identified by `id`. Provide the unified AdsOrganization fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchAdsOrganization" method="patch" path="/ads/{connection_id}/organization/{id}" example="ads_organization" -->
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

    res, err := s.Ads.PatchAdsOrganization(ctx, operations.PatchAdsOrganizationRequest{
        AdsOrganization: shared.AdsOrganization{
            AccountNumber: unifiedgosdk.Pointer("TgWQyrQXzW"),
            CreatedAt: types.MustNewTimeFromString("2020-07-23T21:47:11.440Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            ID: unifiedgosdk.Pointer("397717cf-de86-48a8-b92a-9d1642988faf"),
            Managers: []shared.AdsManager{},
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Ullrich, Collier and Metz"),
            Status: shared.AdsOrganizationStatusProcessing.ToPointer(),
            Timezone: unifiedgosdk.Pointer("Pacific/Kanton"),
            UpdatedAt: types.MustNewTimeFromString("2026-05-28T01:26:58.058Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsOrganization != nil {
        switch res.AdsOrganization.Mapped.Type {
            case shared.AdsOrganizationMappedTypeMapOfAny:
                // res.AdsOrganization.Mapped.MapOfAny is populated
            case shared.AdsOrganizationMappedTypeStr:
                // res.AdsOrganization.Mapped.Str is populated
            case shared.AdsOrganizationMappedTypeNumber:
                // res.AdsOrganization.Mapped.Number is populated
            case shared.AdsOrganizationMappedTypeBoolean:
                // res.AdsOrganization.Mapped.Boolean is populated
            case shared.AdsOrganizationMappedTypeArrayOfAdsOrganization5:
                // res.AdsOrganization.Mapped.ArrayOfAdsOrganization5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.PatchAdsOrganizationRequest](../../pkg/models/operations/patchadsorganizationrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.PatchAdsOrganizationResponse](../../pkg/models/operations/patchadsorganizationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveAdsAd

Deletes the AdsAd identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeAdsAd" method="delete" path="/ads/{connection_id}/ad/{id}" -->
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

    res, err := s.Ads.RemoveAdsAd(ctx, operations.RemoveAdsAdRequest{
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

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `ctx`                                                                              | [context.Context](https://pkg.go.dev/context#Context)                              | :heavy_check_mark:                                                                 | The context to use for the request.                                                |
| `request`                                                                          | [operations.RemoveAdsAdRequest](../../pkg/models/operations/removeadsadrequest.md) | :heavy_check_mark:                                                                 | The request object to use for the request.                                         |
| `opts`                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                       | :heavy_minus_sign:                                                                 | The options for this request.                                                      |

### Response

**[*operations.RemoveAdsAdResponse](../../pkg/models/operations/removeadsadresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveAdsAudience

Deletes the AdsAudience identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeAdsAudience" method="delete" path="/ads/{connection_id}/audience/{id}" -->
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

    res, err := s.Ads.RemoveAdsAudience(ctx, operations.RemoveAdsAudienceRequest{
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
| `request`                                                                                      | [operations.RemoveAdsAudienceRequest](../../pkg/models/operations/removeadsaudiencerequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.RemoveAdsAudienceResponse](../../pkg/models/operations/removeadsaudienceresponse.md), error**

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

    res, err := s.Ads.RemoveAdsCampaign(ctx, operations.RemoveAdsCampaignRequest{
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

## RemoveAdsConversion

Deletes the AdsConversion identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeAdsConversion" method="delete" path="/ads/{connection_id}/conversion/{id}" -->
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

    res, err := s.Ads.RemoveAdsConversion(ctx, operations.RemoveAdsConversionRequest{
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

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.RemoveAdsConversionRequest](../../pkg/models/operations/removeadsconversionrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.RemoveAdsConversionResponse](../../pkg/models/operations/removeadsconversionresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveAdsCreative

Deletes the AdsCreative identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeAdsCreative" method="delete" path="/ads/{connection_id}/creative/{id}" -->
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

    res, err := s.Ads.RemoveAdsCreative(ctx, operations.RemoveAdsCreativeRequest{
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
| `request`                                                                                      | [operations.RemoveAdsCreativeRequest](../../pkg/models/operations/removeadscreativerequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.RemoveAdsCreativeResponse](../../pkg/models/operations/removeadscreativeresponse.md), error**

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

    res, err := s.Ads.RemoveAdsGroup(ctx, operations.RemoveAdsGroupRequest{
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

## RemoveAdsInsertionorder

Deletes the AdsInsertionorder identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeAdsInsertionorder" method="delete" path="/ads/{connection_id}/insertionorder/{id}" -->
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

    res, err := s.Ads.RemoveAdsInsertionorder(ctx, operations.RemoveAdsInsertionorderRequest{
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

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                      | :heavy_check_mark:                                                                                         | The context to use for the request.                                                                        |
| `request`                                                                                                  | [operations.RemoveAdsInsertionorderRequest](../../pkg/models/operations/removeadsinsertionorderrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.RemoveAdsInsertionorderResponse](../../pkg/models/operations/removeadsinsertionorderresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveAdsKeyword

Deletes the AdsKeyword identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeAdsKeyword" method="delete" path="/ads/{connection_id}/keyword/{id}" -->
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

    res, err := s.Ads.RemoveAdsKeyword(ctx, operations.RemoveAdsKeywordRequest{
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
| `request`                                                                                    | [operations.RemoveAdsKeywordRequest](../../pkg/models/operations/removeadskeywordrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.RemoveAdsKeywordResponse](../../pkg/models/operations/removeadskeywordresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveAdsOrganization

Deletes the AdsOrganization identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeAdsOrganization" method="delete" path="/ads/{connection_id}/organization/{id}" -->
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

    res, err := s.Ads.RemoveAdsOrganization(ctx, operations.RemoveAdsOrganizationRequest{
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
| `request`                                                                                              | [operations.RemoveAdsOrganizationRequest](../../pkg/models/operations/removeadsorganizationrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.RemoveAdsOrganizationResponse](../../pkg/models/operations/removeadsorganizationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateAdsAd

Updates the AdsAd identified by `id`. Provide the unified AdsAd fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateAdsAd" method="put" path="/ads/{connection_id}/ad/{id}" example="ads_ad" -->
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

    res, err := s.Ads.UpdateAdsAd(ctx, operations.UpdateAdsAdRequest{
        AdsAd: shared.AdsAd{
            AdCopy: unifiedgosdk.Pointer("Unde ultio vilicus auditor capio reiciendis adsum paulatim admoveo. Collum accommodo adficio capto sed accedo vespillo carpo dolor decet. Comptus tenuis torqueo cum tergeo comedo colo adeo."),
            AdType: shared.AdTypeSocial.ToPointer(),
            AdvertiserName: unifiedgosdk.Pointer("Johnson, Dach and Gerlach"),
            CreatedAt: types.MustNewTimeFromString("2022-11-08T03:38:20.978Z"),
            CreativeAssetURL: unifiedgosdk.Pointer("https://picsum.photos/seed/RjqoANMizQ/2569/2440"),
            Description: unifiedgosdk.Pointer("Adulescens cursim clam vorago fugiat amitto tardus bibo."),
            EffectiveStatus: shared.EffectiveStatusRemoved.ToPointer(),
            FinalURL: unifiedgosdk.Pointer("https://tight-horde.biz"),
            ID: unifiedgosdk.Pointer("936dfce1-fa8b-4651-9539-35ec1c91f779"),
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Rau, Runolfsson and Leannon"),
            Status: shared.AdsAdStatusArchived.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-07-15T10:28:27.766Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsAd != nil {
        switch res.AdsAd.Mapped.Type {
            case shared.AdsAdMappedTypeMapOfAny:
                // res.AdsAd.Mapped.MapOfAny is populated
            case shared.AdsAdMappedTypeStr:
                // res.AdsAd.Mapped.Str is populated
            case shared.AdsAdMappedTypeNumber:
                // res.AdsAd.Mapped.Number is populated
            case shared.AdsAdMappedTypeBoolean:
                // res.AdsAd.Mapped.Boolean is populated
            case shared.AdsAdMappedTypeArrayOfAdsAd5:
                // res.AdsAd.Mapped.ArrayOfAdsAd5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `ctx`                                                                              | [context.Context](https://pkg.go.dev/context#Context)                              | :heavy_check_mark:                                                                 | The context to use for the request.                                                |
| `request`                                                                          | [operations.UpdateAdsAdRequest](../../pkg/models/operations/updateadsadrequest.md) | :heavy_check_mark:                                                                 | The request object to use for the request.                                         |
| `opts`                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                       | :heavy_minus_sign:                                                                 | The options for this request.                                                      |

### Response

**[*operations.UpdateAdsAdResponse](../../pkg/models/operations/updateadsadresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateAdsAsset

Updates the AdsAsset identified by `id`. Provide the unified AdsAsset fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateAdsAsset" method="put" path="/ads/{connection_id}/asset/{id}" example="ads_asset" -->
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

    res, err := s.Ads.UpdateAdsAsset(ctx, operations.UpdateAdsAssetRequest{
        AdsAsset: shared.AdsAsset{
            CreatedAt: types.MustNewTimeFromString("2020-03-27T20:14:38.603Z"),
            Descriptions: []string{
                "incidunt terga nobis",
                "talus coma alienus",
            },
            FinalURL: unifiedgosdk.Pointer("https://distant-rosemary.org/"),
            ID: unifiedgosdk.Pointer("886bd4df-7af1-4a1b-942c-ec089b65d23f"),
            IsOrganizationLevel: unifiedgosdk.Pointer(false),
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Gibson and Sons"),
            Text: unifiedgosdk.Pointer("Shop now"),
            Type: shared.AdsAssetTypeSitelink.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2020-07-11T20:11:04.842Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsAsset != nil {
        switch res.AdsAsset.Mapped.Type {
            case shared.AdsAssetMappedTypeMapOfAny:
                // res.AdsAsset.Mapped.MapOfAny is populated
            case shared.AdsAssetMappedTypeStr:
                // res.AdsAsset.Mapped.Str is populated
            case shared.AdsAssetMappedTypeNumber:
                // res.AdsAsset.Mapped.Number is populated
            case shared.AdsAssetMappedTypeBoolean:
                // res.AdsAsset.Mapped.Boolean is populated
            case shared.AdsAssetMappedTypeArrayOfAdsAsset5:
                // res.AdsAsset.Mapped.ArrayOfAdsAsset5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.UpdateAdsAssetRequest](../../pkg/models/operations/updateadsassetrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.UpdateAdsAssetResponse](../../pkg/models/operations/updateadsassetresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateAdsAudience

Updates the AdsAudience identified by `id`. Provide the unified AdsAudience fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateAdsAudience" method="put" path="/ads/{connection_id}/audience/{id}" example="ads_audience" -->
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

    res, err := s.Ads.UpdateAdsAudience(ctx, operations.UpdateAdsAudienceRequest{
        AdsAudience: shared.AdsAudience{
            CreatedAt: types.MustNewTimeFromString("2023-11-10T10:18:59.315Z"),
            ID: unifiedgosdk.Pointer("30c22538-8d19-4726-8aaf-fccdb8bdc5d2"),
            IsReadOnly: unifiedgosdk.Pointer(false),
            MatchRatePercent: unifiedgosdk.Pointer[float64](32.0),
            MembershipDurationDays: unifiedgosdk.Pointer[float64](30.0),
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Customers"),
            Size: unifiedgosdk.Pointer[float64](352652.0),
            Status: shared.AdsAudienceStatusActive.ToPointer(),
            Type: shared.AdsAudienceTypeLookalike.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-09-22T19:38:20.347Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsAudience != nil {
        switch res.AdsAudience.Mapped.Type {
            case shared.AdsAudienceMappedTypeMapOfAny:
                // res.AdsAudience.Mapped.MapOfAny is populated
            case shared.AdsAudienceMappedTypeStr:
                // res.AdsAudience.Mapped.Str is populated
            case shared.AdsAudienceMappedTypeNumber:
                // res.AdsAudience.Mapped.Number is populated
            case shared.AdsAudienceMappedTypeBoolean:
                // res.AdsAudience.Mapped.Boolean is populated
            case shared.AdsAudienceMappedTypeArrayOfAdsAudience5:
                // res.AdsAudience.Mapped.ArrayOfAdsAudience5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.UpdateAdsAudienceRequest](../../pkg/models/operations/updateadsaudiencerequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.UpdateAdsAudienceResponse](../../pkg/models/operations/updateadsaudienceresponse.md), error**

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

    res, err := s.Ads.UpdateAdsCampaign(ctx, operations.UpdateAdsCampaignRequest{
        AdsCampaign: shared.AdsCampaign{
            BudgetAmount: unifiedgosdk.Pointer[float64](8743.179536121897),
            BudgetPeriod: shared.BudgetPeriodMonthly.ToPointer(),
            Category: unifiedgosdk.Pointer("CREDIT"),
            CreatedAt: types.MustNewTimeFromString("2022-05-21T08:51:41.868Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            EffectiveStatus: shared.AdsCampaignEffectiveStatusNotEligible.ToPointer(),
            EndAt: types.MustNewTimeFromString("2025-07-16T03:49:54.848Z"),
            ID: unifiedgosdk.Pointer("511ab419-ca22-4d68-b79e-62b024cae829"),
            Labels: []string{
                "adsuesco",
            },
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Davis-Ziemann - Gerhold"),
            StartAt: types.MustNewTimeFromString("2022-07-23T22:41:29.712Z"),
            Status: shared.AdsCampaignStatusProcessingFailed.ToPointer(),
            Targeting: &shared.PropertyAdsCampaignTargeting{},
            TotalSpendAmount: unifiedgosdk.Pointer[float64](2349.8642875347286),
            UpdatedAt: types.MustNewTimeFromString("2026-02-24T12:44:36.237Z"),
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

## UpdateAdsConversion

Updates the AdsConversion identified by `id`. Provide the unified AdsConversion fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateAdsConversion" method="put" path="/ads/{connection_id}/conversion/{id}" example="ads_conversion" -->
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

    res, err := s.Ads.UpdateAdsConversion(ctx, operations.UpdateAdsConversionRequest{
        AdsConversion: shared.AdsConversion{
            Category: shared.AdsConversionCategoryDownload.ToPointer(),
            CountType: shared.CountTypeOne.ToPointer(),
            CreatedAt: types.MustNewTimeFromString("2023-01-11T01:33:27.791Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            DefaultValueAmount: unifiedgosdk.Pointer[float64](61.52031909348443),
            ID: unifiedgosdk.Pointer("7770570e-07c6-4370-95b8-4a367b384166"),
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Phone call"),
            PostClickWindowDays: unifiedgosdk.Pointer[float64](30.0),
            PostViewWindowDays: unifiedgosdk.Pointer[float64](1.0),
            Status: shared.AdsConversionStatusActive.ToPointer(),
            Type: shared.AdsConversionTypeOther.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-10-31T10:21:14.996Z"),
            URLRules: []shared.AdsConversionURLRule{
                shared.AdsConversionURLRule{
                    MatchType: shared.MatchTypeContains,
                    Value: "thank-you",
                },
            },
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsConversion != nil {
        switch res.AdsConversion.Mapped.Type {
            case shared.AdsConversionMappedTypeMapOfAny:
                // res.AdsConversion.Mapped.MapOfAny is populated
            case shared.AdsConversionMappedTypeStr:
                // res.AdsConversion.Mapped.Str is populated
            case shared.AdsConversionMappedTypeNumber:
                // res.AdsConversion.Mapped.Number is populated
            case shared.AdsConversionMappedTypeBoolean:
                // res.AdsConversion.Mapped.Boolean is populated
            case shared.AdsConversionMappedTypeArrayOfAdsConversion5:
                // res.AdsConversion.Mapped.ArrayOfAdsConversion5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.UpdateAdsConversionRequest](../../pkg/models/operations/updateadsconversionrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.UpdateAdsConversionResponse](../../pkg/models/operations/updateadsconversionresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateAdsCreative

Updates the AdsCreative identified by `id`. Provide the unified AdsCreative fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateAdsCreative" method="put" path="/ads/{connection_id}/creative/{id}" example="ads_creative" -->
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

    res, err := s.Ads.UpdateAdsCreative(ctx, operations.UpdateAdsCreativeRequest{
        AdsCreative: shared.AdsCreative{
            CreatedAt: types.MustNewTimeFromString("2020-02-17T11:24:51.093Z"),
            ID: unifiedgosdk.Pointer("141ce28c-2849-4c49-9285-d9f9edd96330"),
            Labels: []string{
                "ventosus",
                "in",
                "delego",
            },
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Sauer, Stiedemann and Bauch"),
            Status: shared.AdsCreativeStatusPaused.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2021-07-11T04:12:53.645Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsCreative != nil {
        switch res.AdsCreative.Mapped.Type {
            case shared.AdsCreativeMappedTypeMapOfAny:
                // res.AdsCreative.Mapped.MapOfAny is populated
            case shared.AdsCreativeMappedTypeStr:
                // res.AdsCreative.Mapped.Str is populated
            case shared.AdsCreativeMappedTypeNumber:
                // res.AdsCreative.Mapped.Number is populated
            case shared.AdsCreativeMappedTypeBoolean:
                // res.AdsCreative.Mapped.Boolean is populated
            case shared.AdsCreativeMappedTypeArrayOfAdsCreative5:
                // res.AdsCreative.Mapped.ArrayOfAdsCreative5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.UpdateAdsCreativeRequest](../../pkg/models/operations/updateadscreativerequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.UpdateAdsCreativeResponse](../../pkg/models/operations/updateadscreativeresponse.md), error**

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

    res, err := s.Ads.UpdateAdsGroup(ctx, operations.UpdateAdsGroupRequest{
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

## UpdateAdsInsertionorder

Updates the AdsInsertionorder identified by `id`. Provide the unified AdsInsertionorder fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateAdsInsertionorder" method="put" path="/ads/{connection_id}/insertionorder/{id}" example="ads_insertionorder" -->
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

    res, err := s.Ads.UpdateAdsInsertionorder(ctx, operations.UpdateAdsInsertionorderRequest{
        AdsInsertionorder: shared.AdsInsertionorder{
            CreatedAt: types.MustNewTimeFromString("2021-04-10T06:57:36.611Z"),
            ID: unifiedgosdk.Pointer("a9409e29-c4c3-4cf2-83a2-9bda54b7670a"),
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Barton, Gorczany and Marks"),
            Status: shared.AdsInsertionorderStatusUnspecified.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2021-04-29T10:18:05.163Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsInsertionorder != nil {
        switch res.AdsInsertionorder.Mapped.Type {
            case shared.AdsInsertionorderMappedTypeMapOfAny:
                // res.AdsInsertionorder.Mapped.MapOfAny is populated
            case shared.AdsInsertionorderMappedTypeStr:
                // res.AdsInsertionorder.Mapped.Str is populated
            case shared.AdsInsertionorderMappedTypeNumber:
                // res.AdsInsertionorder.Mapped.Number is populated
            case shared.AdsInsertionorderMappedTypeBoolean:
                // res.AdsInsertionorder.Mapped.Boolean is populated
            case shared.AdsInsertionorderMappedTypeArrayOfAdsInsertionorder5:
                // res.AdsInsertionorder.Mapped.ArrayOfAdsInsertionorder5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                      | :heavy_check_mark:                                                                                         | The context to use for the request.                                                                        |
| `request`                                                                                                  | [operations.UpdateAdsInsertionorderRequest](../../pkg/models/operations/updateadsinsertionorderrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.UpdateAdsInsertionorderResponse](../../pkg/models/operations/updateadsinsertionorderresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateAdsKeyword

Updates the AdsKeyword identified by `id`. Provide the unified AdsKeyword fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateAdsKeyword" method="put" path="/ads/{connection_id}/keyword/{id}" example="ads_keyword" -->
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

    res, err := s.Ads.UpdateAdsKeyword(ctx, operations.UpdateAdsKeywordRequest{
        AdsKeyword: shared.AdsKeyword{
            ApprovalStatus: shared.AdsKeywordApprovalStatusApprovedLimited.ToPointer(),
            BidAmount: unifiedgosdk.Pointer[float64](1.4326869390904902),
            CreatedAt: types.MustNewTimeFromString("2019-02-09T06:31:13.682Z"),
            FinalURL: unifiedgosdk.Pointer("https://focused-utilization.info/"),
            ID: unifiedgosdk.Pointer("81033da4-c1ed-4247-ba50-2b165e3b37e4"),
            IsNegative: unifiedgosdk.Pointer(false),
            MatchType: shared.AdsKeywordMatchTypePhrase.ToPointer(),
            Metadata: []shared.AdsMetadata{},
            QualityScore: unifiedgosdk.Pointer[float64](10.0),
            Status: shared.AdsKeywordStatusPaused.ToPointer(),
            Text: "trail running shoes",
            UpdatedAt: types.MustNewTimeFromString("2020-12-18T18:02:52.252Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsKeyword != nil {
        switch res.AdsKeyword.Mapped.Type {
            case shared.AdsKeywordMappedTypeMapOfAny:
                // res.AdsKeyword.Mapped.MapOfAny is populated
            case shared.AdsKeywordMappedTypeStr:
                // res.AdsKeyword.Mapped.Str is populated
            case shared.AdsKeywordMappedTypeNumber:
                // res.AdsKeyword.Mapped.Number is populated
            case shared.AdsKeywordMappedTypeBoolean:
                // res.AdsKeyword.Mapped.Boolean is populated
            case shared.AdsKeywordMappedTypeArrayOfAdsKeyword5:
                // res.AdsKeyword.Mapped.ArrayOfAdsKeyword5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.UpdateAdsKeywordRequest](../../pkg/models/operations/updateadskeywordrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.UpdateAdsKeywordResponse](../../pkg/models/operations/updateadskeywordresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateAdsOrganization

Updates the AdsOrganization identified by `id`. Provide the unified AdsOrganization fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateAdsOrganization" method="put" path="/ads/{connection_id}/organization/{id}" example="ads_organization" -->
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

    res, err := s.Ads.UpdateAdsOrganization(ctx, operations.UpdateAdsOrganizationRequest{
        AdsOrganization: shared.AdsOrganization{
            AccountNumber: unifiedgosdk.Pointer("TgWQyrQXzW"),
            CreatedAt: types.MustNewTimeFromString("2020-07-23T21:47:11.440Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            ID: unifiedgosdk.Pointer("397717cf-de86-48a8-b92a-9d1642988faf"),
            Managers: []shared.AdsManager{},
            Metadata: []shared.AdsMetadata{},
            Name: unifiedgosdk.Pointer("Ullrich, Collier and Metz"),
            Status: shared.AdsOrganizationStatusProcessing.ToPointer(),
            Timezone: unifiedgosdk.Pointer("Pacific/Kanton"),
            UpdatedAt: types.MustNewTimeFromString("2026-05-28T01:26:58.058Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsOrganization != nil {
        switch res.AdsOrganization.Mapped.Type {
            case shared.AdsOrganizationMappedTypeMapOfAny:
                // res.AdsOrganization.Mapped.MapOfAny is populated
            case shared.AdsOrganizationMappedTypeStr:
                // res.AdsOrganization.Mapped.Str is populated
            case shared.AdsOrganizationMappedTypeNumber:
                // res.AdsOrganization.Mapped.Number is populated
            case shared.AdsOrganizationMappedTypeBoolean:
                // res.AdsOrganization.Mapped.Boolean is populated
            case shared.AdsOrganizationMappedTypeArrayOfAdsOrganization5:
                // res.AdsOrganization.Mapped.ArrayOfAdsOrganization5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.UpdateAdsOrganizationRequest](../../pkg/models/operations/updateadsorganizationrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.UpdateAdsOrganizationResponse](../../pkg/models/operations/updateadsorganizationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |