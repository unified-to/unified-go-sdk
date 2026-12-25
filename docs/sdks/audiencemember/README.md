# Audiencemember

## Overview

### Available Operations

* [CreateAdsAudiencemember](#createadsaudiencemember) - Create an audiencemember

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

    res, err := s.Audiencemember.CreateAdsAudiencemember(ctx, operations.CreateAdsAudiencememberRequest{
        AdsAudiencemember: shared.AdsAudiencemember{
            Action: shared.ActionAdd.ToPointer(),
            CreatedAt: types.MustNewTimeFromString("2021-05-06T13:32:24.653Z"),
            ID: unifiedgosdk.Pointer("87407730-9a1f-4628-b584-ced4c3d1d456"),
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
            UpdatedAt: types.MustNewTimeFromString("2025-07-10T16:48:43.121Z"),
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