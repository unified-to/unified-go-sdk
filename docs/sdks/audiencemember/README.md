# Audiencemember

## Overview

### Available Operations

* [CreateAdsAudiencemember](#createadsaudiencemember) - Create an audiencemember

## CreateAdsAudiencemember

Creates a AdsAudiencemember. Provide the unified AdsAudiencemember fields in the request body; they are mapped to the provider's API. Returns the created AdsAudiencemember.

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

    res, err := s.Audiencemember.CreateAdsAudiencemember(ctx, operations.CreateAdsAudiencememberRequest{
        AdsAudiencemember: shared.AdsAudiencemember{
            Action: shared.ActionAdd.ToPointer(),
            AdPersonalizationConsent: shared.AdPersonalizationConsentGranted.ToPointer(),
            AdUserDataConsent: shared.AdUserDataConsentGranted.ToPointer(),
            CompanyName: unifiedgosdk.Pointer("Crist, Moen and Shanahan"),
            Country: unifiedgosdk.Pointer("US"),
            CreatedAt: types.MustNewTimeFromString("2021-05-06T13:32:24.653Z"),
            Emails: []string{
                "Dolly.Johnson30@gmail.com",
            },
            FirstName: unifiedgosdk.Pointer("Amber"),
            ID: unifiedgosdk.Pointer("c3707ad2-093d-42c4-8128-74269d38841e"),
            JobTitle: unifiedgosdk.Pointer("Chief Assurance Administrator"),
            LastName: unifiedgosdk.Pointer("O'Reilly"),
            Metadata: []shared.AdsMetadata{},
            PostalCode: unifiedgosdk.Pointer("92677"),
            UpdatedAt: types.MustNewTimeFromString("2025-09-06T05:24:24.416Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AdsAudiencemember != nil {
        // handle response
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