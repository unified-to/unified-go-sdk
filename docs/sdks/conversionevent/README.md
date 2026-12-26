# Conversionevent

## Overview

### Available Operations

* [CreateAdsConversionevent](#createadsconversionevent) - Create a conversionevent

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

    res, err := s.Conversionevent.CreateAdsConversionevent(ctx, operations.CreateAdsConversioneventRequest{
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