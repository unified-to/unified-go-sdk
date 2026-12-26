# Property

## Overview

### Available Operations

* [CreateAnalyticsProperty](#createanalyticsproperty) - Create a property
* [CreatePropertyBuilding](#createpropertybuilding) - Create a building
* [CreatePropertyCharge](#createpropertycharge) - Create a charge
* [CreatePropertyConversation](#createpropertyconversation) - Create a conversation
* [CreatePropertyGuest](#createpropertyguest) - Create a guest
* [CreatePropertyLease](#createpropertylease) - Create a lease
* [CreatePropertyListing](#createpropertylisting) - Create a listing
* [CreatePropertyPayment](#createpropertypayment) - Create a payment
* [CreatePropertyProspect](#createpropertyprospect) - Create a prospect
* [CreatePropertyQuote](#createpropertyquote) - Create a quote
* [CreatePropertyReservation](#createpropertyreservation) - Create a reservation
* [CreatePropertyResident](#createpropertyresident) - Create a resident
* [CreatePropertyUnit](#createpropertyunit) - Create an unit
* [CreatePropertyWorkorder](#createpropertyworkorder) - Create a workorder
* [GetAnalyticsProperty](#getanalyticsproperty) - Retrieve a property
* [GetPropertyBuilding](#getpropertybuilding) - Retrieve a building
* [GetPropertyCharge](#getpropertycharge) - Retrieve a charge
* [GetPropertyConversation](#getpropertyconversation) - Retrieve a conversation
* [GetPropertyGuest](#getpropertyguest) - Retrieve a guest
* [GetPropertyLease](#getpropertylease) - Retrieve a lease
* [GetPropertyListing](#getpropertylisting) - Retrieve a listing
* [GetPropertyPayment](#getpropertypayment) - Retrieve a payment
* [GetPropertyProspect](#getpropertyprospect) - Retrieve a prospect
* [GetPropertyRateplan](#getpropertyrateplan) - Retrieve a rateplan
* [GetPropertyReservation](#getpropertyreservation) - Retrieve a reservation
* [GetPropertyResident](#getpropertyresident) - Retrieve a resident
* [GetPropertyReview](#getpropertyreview) - Retrieve a review
* [GetPropertyUnit](#getpropertyunit) - Retrieve an unit
* [GetPropertyUnittype](#getpropertyunittype) - Retrieve an unittype
* [GetPropertyWorkorder](#getpropertyworkorder) - Retrieve a workorder
* [ListAnalyticsProperties](#listanalyticsproperties) - List all properties
* [ListPropertyAvailabilities](#listpropertyavailabilities) - List all availabilities
* [ListPropertyBuildings](#listpropertybuildings) - List all buildings
* [ListPropertyCharges](#listpropertycharges) - List all charges
* [ListPropertyConversations](#listpropertyconversations) - List all conversations
* [ListPropertyGuests](#listpropertyguests) - List all guests
* [ListPropertyLeases](#listpropertyleases) - List all leases
* [ListPropertyListings](#listpropertylistings) - List all listings
* [ListPropertyPayments](#listpropertypayments) - List all payments
* [ListPropertyProspects](#listpropertyprospects) - List all prospects
* [ListPropertyRateplans](#listpropertyrateplans) - List all rateplans
* [ListPropertyReservations](#listpropertyreservations) - List all reservations
* [ListPropertyResidents](#listpropertyresidents) - List all residents
* [ListPropertyReviews](#listpropertyreviews) - List all reviews
* [ListPropertyUnits](#listpropertyunits) - List all units
* [ListPropertyUnittypes](#listpropertyunittypes) - List all unittypes
* [ListPropertyWorkorders](#listpropertyworkorders) - List all workorders
* [PatchAnalyticsProperty](#patchanalyticsproperty) - Update a property
* [PatchPropertyBuilding](#patchpropertybuilding) - Update a building
* [PatchPropertyCharge](#patchpropertycharge) - Update a charge
* [PatchPropertyGuest](#patchpropertyguest) - Update a guest
* [PatchPropertyLease](#patchpropertylease) - Update a lease
* [PatchPropertyListing](#patchpropertylisting) - Update a listing
* [PatchPropertyPayment](#patchpropertypayment) - Update a payment
* [PatchPropertyProspect](#patchpropertyprospect) - Update a prospect
* [PatchPropertyReservation](#patchpropertyreservation) - Update a reservation
* [PatchPropertyResident](#patchpropertyresident) - Update a resident
* [PatchPropertyReview](#patchpropertyreview) - Update a review
* [PatchPropertyUnit](#patchpropertyunit) - Update an unit
* [PatchPropertyWorkorder](#patchpropertyworkorder) - Update a workorder
* [RemoveAnalyticsProperty](#removeanalyticsproperty) - Remove a property
* [RemovePropertyBuilding](#removepropertybuilding) - Remove a building
* [RemovePropertyCharge](#removepropertycharge) - Remove a charge
* [RemovePropertyGuest](#removepropertyguest) - Remove a guest
* [RemovePropertyLease](#removepropertylease) - Remove a lease
* [RemovePropertyListing](#removepropertylisting) - Remove a listing
* [RemovePropertyPayment](#removepropertypayment) - Remove a payment
* [RemovePropertyProspect](#removepropertyprospect) - Remove a prospect
* [RemovePropertyReservation](#removepropertyreservation) - Remove a reservation
* [RemovePropertyResident](#removepropertyresident) - Remove a resident
* [RemovePropertyUnit](#removepropertyunit) - Remove an unit
* [RemovePropertyWorkorder](#removepropertyworkorder) - Remove a workorder
* [UpdateAnalyticsProperty](#updateanalyticsproperty) - Update a property
* [UpdatePropertyBuilding](#updatepropertybuilding) - Update a building
* [UpdatePropertyCharge](#updatepropertycharge) - Update a charge
* [UpdatePropertyGuest](#updatepropertyguest) - Update a guest
* [UpdatePropertyLease](#updatepropertylease) - Update a lease
* [UpdatePropertyListing](#updatepropertylisting) - Update a listing
* [UpdatePropertyPayment](#updatepropertypayment) - Update a payment
* [UpdatePropertyProspect](#updatepropertyprospect) - Update a prospect
* [UpdatePropertyReservation](#updatepropertyreservation) - Update a reservation
* [UpdatePropertyResident](#updatepropertyresident) - Update a resident
* [UpdatePropertyReview](#updatepropertyreview) - Update a review
* [UpdatePropertyUnit](#updatepropertyunit) - Update an unit
* [UpdatePropertyWorkorder](#updatepropertyworkorder) - Update a workorder

## CreateAnalyticsProperty

Creates a AnalyticsProperty. Provide the unified AnalyticsProperty fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AnalyticsProperty.

### Example Usage

<!-- UsageSnippet language="go" operationID="createAnalyticsProperty" method="post" path="/analytics/{connection_id}/property" example="analytics_property" -->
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

    res, err := s.Property.CreateAnalyticsProperty(ctx, operations.CreateAnalyticsPropertyRequest{
        AnalyticsProperty: shared.AnalyticsProperty{
            CreatedAt: types.MustNewTimeFromString("2021-09-05T19:04:58.430Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            ID: unifiedgosdk.Pointer("02ed1102-740e-4337-aae4-12a15c128626"),
            Name: unifiedgosdk.Pointer("Graham - Glover"),
            Timezone: unifiedgosdk.Pointer("UTC"),
            UpdatedAt: types.MustNewTimeFromString("2021-09-15T04:05:27.512Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AnalyticsProperty != nil {
        switch res.AnalyticsProperty.Mapped.Type {
            case shared.AnalyticsPropertyMappedTypeMapOfAny:
                // res.AnalyticsProperty.Mapped.MapOfAny is populated
            case shared.AnalyticsPropertyMappedTypeStr:
                // res.AnalyticsProperty.Mapped.Str is populated
            case shared.AnalyticsPropertyMappedTypeNumber:
                // res.AnalyticsProperty.Mapped.Number is populated
            case shared.AnalyticsPropertyMappedTypeBoolean:
                // res.AnalyticsProperty.Mapped.Boolean is populated
            case shared.AnalyticsPropertyMappedTypeArrayOfAnalyticsProperty5:
                // res.AnalyticsProperty.Mapped.ArrayOfAnalyticsProperty5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                      | :heavy_check_mark:                                                                                         | The context to use for the request.                                                                        |
| `request`                                                                                                  | [operations.CreateAnalyticsPropertyRequest](../../pkg/models/operations/createanalyticspropertyrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.CreateAnalyticsPropertyResponse](../../pkg/models/operations/createanalyticspropertyresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreatePropertyBuilding

Creates a PropertyBuilding. Provide the unified PropertyBuilding fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyBuilding.

### Example Usage

<!-- UsageSnippet language="go" operationID="createPropertyBuilding" method="post" path="/property/{connection_id}/building" example="property_building" -->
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

    res, err := s.Property.CreatePropertyBuilding(ctx, operations.CreatePropertyBuildingRequest{
        PropertyBuilding: shared.PropertyBuilding{
            Address: &shared.PropertyPropertyBuildingAddress{
                Address1: unifiedgosdk.Pointer("29067 West Street"),
                City: unifiedgosdk.Pointer("West Noemy"),
                Country: unifiedgosdk.Pointer("United States"),
                CountryCode: unifiedgosdk.Pointer("US"),
                PostalCode: unifiedgosdk.Pointer("72912-3359"),
                Region: unifiedgosdk.Pointer("Arkansas"),
                RegionCode: unifiedgosdk.Pointer("NJ"),
            },
            CreatedAt: types.MustNewTimeFromString("2023-05-07T18:53:59.761Z"),
            Description: unifiedgosdk.Pointer("Auctus asporto deserunt uredo vae adsidue mollitia laboriosam temeritas cerno. Venustas maiores consectetur. Cito somnus provident."),
            Emails: []shared.PropertyEmail{
                shared.PropertyEmail{
                    Email: "Nathan_Walter@gmail.com",
                    Type: shared.PropertyEmailTypeWork.ToPointer(),
                },
            },
            ID: unifiedgosdk.Pointer("37519976-40f3-47c8-8f5a-3e0475f62f4f"),
            ImageUrls: []string{
                "https://picsum.photos/seed/iKwTH/3933/54",
            },
            IsActive: unifiedgosdk.Pointer(false),
            Latitude: unifiedgosdk.Pointer[float64](-57.9167),
            Longitude: unifiedgosdk.Pointer[float64](167.1389),
            Metadata: []shared.PropertyMetadata{},
            Name: unifiedgosdk.Pointer("Murphy Ways Lofts"),
            Telephones: []shared.PropertyTelephone{
                shared.PropertyTelephone{
                    Telephone: "+19309710348",
                    Type: shared.PropertyTelephoneTypeWork.ToPointer(),
                },
            },
            Timezone: unifiedgosdk.Pointer("America/Los_Angeles"),
            Type: shared.PropertyBuildingTypeStudent.ToPointer(),
            UnitCount: unifiedgosdk.Pointer[float64](132.0),
            UpdatedAt: types.MustNewTimeFromString("2026-10-10T09:20:13.094Z"),
            YearBuilt: unifiedgosdk.Pointer[float64](1963.0),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyBuilding != nil {
        switch res.PropertyBuilding.Mapped.Type {
            case shared.PropertyBuildingMappedTypeMapOfAny:
                // res.PropertyBuilding.Mapped.MapOfAny is populated
            case shared.PropertyBuildingMappedTypeStr:
                // res.PropertyBuilding.Mapped.Str is populated
            case shared.PropertyBuildingMappedTypeNumber:
                // res.PropertyBuilding.Mapped.Number is populated
            case shared.PropertyBuildingMappedTypeBoolean:
                // res.PropertyBuilding.Mapped.Boolean is populated
            case shared.PropertyBuildingMappedTypeArrayOfPropertyBuilding5:
                // res.PropertyBuilding.Mapped.ArrayOfPropertyBuilding5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.CreatePropertyBuildingRequest](../../pkg/models/operations/createpropertybuildingrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.CreatePropertyBuildingResponse](../../pkg/models/operations/createpropertybuildingresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreatePropertyCharge

Creates a PropertyCharge. Provide the unified PropertyCharge fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyCharge.

### Example Usage

<!-- UsageSnippet language="go" operationID="createPropertyCharge" method="post" path="/property/{connection_id}/charge" example="property_charge" -->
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

    res, err := s.Property.CreatePropertyCharge(ctx, operations.CreatePropertyChargeRequest{
        PropertyCharge: shared.PropertyCharge{
            BalanceAmount: unifiedgosdk.Pointer[float64](2174.0),
            CreatedAt: types.MustNewTimeFromString("2020-02-13T15:06:35.052Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            DueAt: types.MustNewTimeFromString("2023-06-13T08:54:02.758Z"),
            ID: unifiedgosdk.Pointer("f1daff3f-e973-4d93-a09d-d77150f27482"),
            IsRecurring: unifiedgosdk.Pointer(true),
            Metadata: []shared.PropertyMetadata{},
            Name: unifiedgosdk.Pointer("Rent"),
            PostedAt: types.MustNewTimeFromString("2023-06-13T08:54:02.758Z"),
            TotalAmount: unifiedgosdk.Pointer[float64](2174.0),
            Type: shared.PropertyChargeTypeRent.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2021-08-09T13:34:54.584Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyCharge != nil {
        switch res.PropertyCharge.Mapped.Type {
            case shared.PropertyChargeMappedTypeMapOfAny:
                // res.PropertyCharge.Mapped.MapOfAny is populated
            case shared.PropertyChargeMappedTypeStr:
                // res.PropertyCharge.Mapped.Str is populated
            case shared.PropertyChargeMappedTypeNumber:
                // res.PropertyCharge.Mapped.Number is populated
            case shared.PropertyChargeMappedTypeBoolean:
                // res.PropertyCharge.Mapped.Boolean is populated
            case shared.PropertyChargeMappedTypeArrayOfPropertyCharge5:
                // res.PropertyCharge.Mapped.ArrayOfPropertyCharge5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.CreatePropertyChargeRequest](../../pkg/models/operations/createpropertychargerequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.CreatePropertyChargeResponse](../../pkg/models/operations/createpropertychargeresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreatePropertyConversation

Creates a PropertyConversation. Provide the unified PropertyConversation fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyConversation.

### Example Usage

<!-- UsageSnippet language="go" operationID="createPropertyConversation" method="post" path="/property/{connection_id}/conversation" example="property_conversation" -->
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

    res, err := s.Property.CreatePropertyConversation(ctx, operations.CreatePropertyConversationRequest{
        PropertyConversation: shared.PropertyConversation{
            CreatedAt: types.MustNewTimeFromString("2022-06-20T00:02:46.530Z"),
            GuestName: unifiedgosdk.Pointer("Maida Funk"),
            ID: unifiedgosdk.Pointer("c9ef9841-bb73-4855-897c-6c3bac8d6434"),
            IsUnread: unifiedgosdk.Pointer(false),
            Messages: []shared.PropertyMessage{
                shared.PropertyMessage{
                    Attachments: []shared.PropertyAttachment{},
                    CreatedAt: types.MustNewTimeFromString("2025-05-29T10:28:26.089Z"),
                    ID: unifiedgosdk.Pointer("57958135-4d17-4edd-aa00-62d2cc6e4ca4"),
                    IsAutomatic: unifiedgosdk.Pointer(false),
                    Message: unifiedgosdk.Pointer("Sophismata admitto colo."),
                    SenderName: unifiedgosdk.Pointer("Maida Funk"),
                    SenderType: shared.SenderTypeGuest.ToPointer(),
                },
                shared.PropertyMessage{
                    Attachments: []shared.PropertyAttachment{},
                    CreatedAt: types.MustNewTimeFromString("2026-06-25T04:57:40.729Z"),
                    ID: unifiedgosdk.Pointer("04e92bd0-b947-4349-a9dd-cc06f160f005"),
                    Message: unifiedgosdk.Pointer("Aufero torrens tonsor aequitas torqueo curiositas cimentarius repellendus auditor."),
                    SenderName: unifiedgosdk.Pointer("Alysson Sanford"),
                    SenderType: shared.SenderTypeHost.ToPointer(),
                },
            },
            Metadata: []shared.PropertyMetadata{},
            Source: unifiedgosdk.Pointer("Airbnb"),
            UpdatedAt: types.MustNewTimeFromString("2026-06-25T04:57:40.729Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyConversation != nil {
        switch res.PropertyConversation.Mapped.Type {
            case shared.PropertyConversationMappedTypeMapOfAny:
                // res.PropertyConversation.Mapped.MapOfAny is populated
            case shared.PropertyConversationMappedTypeStr:
                // res.PropertyConversation.Mapped.Str is populated
            case shared.PropertyConversationMappedTypeNumber:
                // res.PropertyConversation.Mapped.Number is populated
            case shared.PropertyConversationMappedTypeBoolean:
                // res.PropertyConversation.Mapped.Boolean is populated
            case shared.PropertyConversationMappedTypeArrayOfPropertyConversation5:
                // res.PropertyConversation.Mapped.ArrayOfPropertyConversation5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                        | Type                                                                                                             | Required                                                                                                         | Description                                                                                                      |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                                            | :heavy_check_mark:                                                                                               | The context to use for the request.                                                                              |
| `request`                                                                                                        | [operations.CreatePropertyConversationRequest](../../pkg/models/operations/createpropertyconversationrequest.md) | :heavy_check_mark:                                                                                               | The request object to use for the request.                                                                       |
| `opts`                                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                                     | :heavy_minus_sign:                                                                                               | The options for this request.                                                                                    |

### Response

**[*operations.CreatePropertyConversationResponse](../../pkg/models/operations/createpropertyconversationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreatePropertyGuest

Creates a PropertyGuest. Provide the unified PropertyGuest fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyGuest.

### Example Usage

<!-- UsageSnippet language="go" operationID="createPropertyGuest" method="post" path="/property/{connection_id}/guest" example="property_guest" -->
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

    res, err := s.Property.CreatePropertyGuest(ctx, operations.CreatePropertyGuestRequest{
        PropertyGuest: shared.PropertyGuest{
            Address: &shared.PropertyPropertyGuestAddress{
                Address1: unifiedgosdk.Pointer("5781 Jules Rest"),
                City: unifiedgosdk.Pointer("Brandiborough"),
                Country: unifiedgosdk.Pointer("Uruguay"),
                CountryCode: unifiedgosdk.Pointer("IS"),
                PostalCode: unifiedgosdk.Pointer("29167"),
                Region: unifiedgosdk.Pointer("Mississippi"),
            },
            CompanyName: unifiedgosdk.Pointer("Hettinger - Lockman"),
            CreatedAt: types.MustNewTimeFromString("2021-10-17T05:59:05.070Z"),
            Emails: []shared.PropertyEmail{
                shared.PropertyEmail{
                    Email: "ed.pacocha@icloud.com",
                    Type: shared.PropertyEmailTypeHome.ToPointer(),
                },
            },
            FirstName: unifiedgosdk.Pointer("Ed"),
            ID: unifiedgosdk.Pointer("4b05ee7d-cd14-4aff-8e21-b0747be55d67"),
            ImageURL: unifiedgosdk.Pointer("https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/48.jpg"),
            Language: unifiedgosdk.Pointer("es"),
            LastName: unifiedgosdk.Pointer("Pacocha"),
            Metadata: []shared.PropertyMetadata{},
            Name: unifiedgosdk.Pointer("Ed Pacocha"),
            Nationality: unifiedgosdk.Pointer("AW"),
            Notes: unifiedgosdk.Pointer("Officia cinis corrumpo conspergo delibero contra bos repellat."),
            Telephones: []shared.PropertyTelephone{
                shared.PropertyTelephone{
                    Telephone: "+14843285877",
                    Type: shared.PropertyTelephoneTypeMobile.ToPointer(),
                },
            },
            UpdatedAt: types.MustNewTimeFromString("2025-08-14T11:19:48.800Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyGuest != nil {
        switch res.PropertyGuest.Mapped.Type {
            case shared.PropertyGuestMappedTypeMapOfAny:
                // res.PropertyGuest.Mapped.MapOfAny is populated
            case shared.PropertyGuestMappedTypeStr:
                // res.PropertyGuest.Mapped.Str is populated
            case shared.PropertyGuestMappedTypeNumber:
                // res.PropertyGuest.Mapped.Number is populated
            case shared.PropertyGuestMappedTypeBoolean:
                // res.PropertyGuest.Mapped.Boolean is populated
            case shared.PropertyGuestMappedTypeArrayOfPropertyGuest5:
                // res.PropertyGuest.Mapped.ArrayOfPropertyGuest5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.CreatePropertyGuestRequest](../../pkg/models/operations/createpropertyguestrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.CreatePropertyGuestResponse](../../pkg/models/operations/createpropertyguestresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreatePropertyLease

Creates a PropertyLease. Provide the unified PropertyLease fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyLease.

### Example Usage

<!-- UsageSnippet language="go" operationID="createPropertyLease" method="post" path="/property/{connection_id}/lease" example="property_lease" -->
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

    res, err := s.Property.CreatePropertyLease(ctx, operations.CreatePropertyLeaseRequest{
        PropertyLease: shared.PropertyLease{
            BalanceAmount: unifiedgosdk.Pointer[float64](0.0),
            CreatedAt: types.MustNewTimeFromString("2023-06-18T17:26:45.443Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            EndAt: types.MustNewTimeFromString("2023-10-11T17:49:50.467Z"),
            ID: unifiedgosdk.Pointer("d52a6b08-9db8-450f-8c14-6134a8803bff"),
            IsMonthToMonth: unifiedgosdk.Pointer(true),
            Metadata: []shared.PropertyMetadata{},
            MoveInAt: types.MustNewTimeFromString("2022-10-11T17:49:50.467Z"),
            Notes: unifiedgosdk.Pointer("Ascisco aliquam vulariter brevis amissio."),
            RentAmount: unifiedgosdk.Pointer[float64](974.0),
            StartAt: types.MustNewTimeFromString("2022-10-11T17:49:50.467Z"),
            Status: shared.PropertyLeaseStatusActive.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-01-27T20:20:49.909Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyLease != nil {
        switch res.PropertyLease.Mapped.Type {
            case shared.PropertyLeaseMappedTypeMapOfAny:
                // res.PropertyLease.Mapped.MapOfAny is populated
            case shared.PropertyLeaseMappedTypeStr:
                // res.PropertyLease.Mapped.Str is populated
            case shared.PropertyLeaseMappedTypeNumber:
                // res.PropertyLease.Mapped.Number is populated
            case shared.PropertyLeaseMappedTypeBoolean:
                // res.PropertyLease.Mapped.Boolean is populated
            case shared.PropertyLeaseMappedTypeArrayOfPropertyLease5:
                // res.PropertyLease.Mapped.ArrayOfPropertyLease5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.CreatePropertyLeaseRequest](../../pkg/models/operations/createpropertyleaserequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.CreatePropertyLeaseResponse](../../pkg/models/operations/createpropertyleaseresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreatePropertyListing

Creates a PropertyListing. Provide the unified PropertyListing fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyListing.

### Example Usage

<!-- UsageSnippet language="go" operationID="createPropertyListing" method="post" path="/property/{connection_id}/listing" example="property_listing" -->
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

    res, err := s.Property.CreatePropertyListing(ctx, operations.CreatePropertyListingRequest{
        PropertyListing: shared.PropertyListing{
            Address: &shared.PropertyPropertyListingAddress{
                Address1: unifiedgosdk.Pointer("7424 1st Avenue"),
                City: unifiedgosdk.Pointer("Porterville"),
                Country: unifiedgosdk.Pointer("United States"),
                CountryCode: unifiedgosdk.Pointer("US"),
                PostalCode: unifiedgosdk.Pointer("95594-3059"),
                Region: unifiedgosdk.Pointer("Louisiana"),
                RegionCode: unifiedgosdk.Pointer("ID"),
            },
            Amenities: []string{
                "Wifi",
                "Kitchen",
                "Free parking",
            },
            Bathrooms: unifiedgosdk.Pointer[float64](1.0),
            Bedrooms: unifiedgosdk.Pointer[float64](4.0),
            Beds: unifiedgosdk.Pointer[float64](8.0),
            Channels: []shared.PropertyChannel{
                shared.PropertyChannel{
                    Name: unifiedgosdk.Pointer("Booking.com"),
                    WebURL: unifiedgosdk.Pointer("https://gentle-flat.name"),
                },
            },
            CheckInEndTime: unifiedgosdk.Pointer("22:00"),
            CheckInStartTime: unifiedgosdk.Pointer("15:00"),
            CheckOutTime: unifiedgosdk.Pointer("11:00"),
            CleaningFeeAmount: unifiedgosdk.Pointer[float64](134.0),
            CreatedAt: types.MustNewTimeFromString("2021-01-08T09:27:35.485Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            Description: unifiedgosdk.Pointer("Cruentus demoror censura caveo sponte statim. Cursim angulus arbitro barba summopere subnecto curto vulticulus comparo surgo. Carmen deputo defluo abscido conatus arbustum sequi abbas complectus demum."),
            HouseRules: unifiedgosdk.Pointer("No smoking. No parties or events."),
            ID: unifiedgosdk.Pointer("bf06a4bd-8eab-4b83-9589-b78af6c6f4c0"),
            ImageUrls: []string{
                "https://picsum.photos/seed/cCdY57x3Vw/2822/2061",
                "https://picsum.photos/seed/nH6zsBCr/1004/2259",
            },
            Latitude: unifiedgosdk.Pointer[float64](-73.4369),
            Longitude: unifiedgosdk.Pointer[float64](97.314),
            MaxNights: unifiedgosdk.Pointer[float64](15.0),
            MaxOccupancy: unifiedgosdk.Pointer[float64](5.0),
            Metadata: []shared.PropertyMetadata{},
            MinNights: unifiedgosdk.Pointer[float64](1.0),
            Name: unifiedgosdk.Pointer("ironclad Loft"),
            Rating: unifiedgosdk.Pointer[float64](4.9),
            ReviewCount: unifiedgosdk.Pointer[float64](343.0),
            StartPriceAmount: unifiedgosdk.Pointer[float64](470.0),
            Timezone: unifiedgosdk.Pointer("America/Los_Angeles"),
            Type: shared.PropertyListingTypeRoom.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-11-01T07:40:44.802Z"),
            WebURL: unifiedgosdk.Pointer("https://oval-junior.info"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyListing != nil {
        switch res.PropertyListing.Mapped.Type {
            case shared.PropertyListingMappedTypeMapOfAny:
                // res.PropertyListing.Mapped.MapOfAny is populated
            case shared.PropertyListingMappedTypeStr:
                // res.PropertyListing.Mapped.Str is populated
            case shared.PropertyListingMappedTypeNumber:
                // res.PropertyListing.Mapped.Number is populated
            case shared.PropertyListingMappedTypeBoolean:
                // res.PropertyListing.Mapped.Boolean is populated
            case shared.PropertyListingMappedTypeArrayOfPropertyListing5:
                // res.PropertyListing.Mapped.ArrayOfPropertyListing5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.CreatePropertyListingRequest](../../pkg/models/operations/createpropertylistingrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.CreatePropertyListingResponse](../../pkg/models/operations/createpropertylistingresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreatePropertyPayment

Creates a PropertyPayment. Provide the unified PropertyPayment fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyPayment.

### Example Usage

<!-- UsageSnippet language="go" operationID="createPropertyPayment" method="post" path="/property/{connection_id}/payment" example="property_payment" -->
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

    res, err := s.Property.CreatePropertyPayment(ctx, operations.CreatePropertyPaymentRequest{
        PropertyPayment: shared.PropertyPayment{
            CreatedAt: types.MustNewTimeFromString("2021-04-12T17:20:54.352Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            ID: unifiedgosdk.Pointer("78091cc2-592c-4488-8fed-876d8b9995cf"),
            Metadata: []shared.PropertyMetadata{},
            Method: shared.MethodDebitCard.ToPointer(),
            Notes: unifiedgosdk.Pointer("Velum sequi sumptus acquiro totus cruciamentum conscendo dolor cruciamentum."),
            PaidAt: types.MustNewTimeFromString("2023-12-18T07:11:07.579Z"),
            Status: shared.PropertyPaymentStatusOther.ToPointer(),
            TotalAmount: unifiedgosdk.Pointer[float64](4484.0),
            UpdatedAt: types.MustNewTimeFromString("2021-12-24T10:47:57.009Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyPayment != nil {
        switch res.PropertyPayment.Mapped.Type {
            case shared.PropertyPaymentMappedTypeMapOfAny:
                // res.PropertyPayment.Mapped.MapOfAny is populated
            case shared.PropertyPaymentMappedTypeStr:
                // res.PropertyPayment.Mapped.Str is populated
            case shared.PropertyPaymentMappedTypeNumber:
                // res.PropertyPayment.Mapped.Number is populated
            case shared.PropertyPaymentMappedTypeBoolean:
                // res.PropertyPayment.Mapped.Boolean is populated
            case shared.PropertyPaymentMappedTypeArrayOfPropertyPayment5:
                // res.PropertyPayment.Mapped.ArrayOfPropertyPayment5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.CreatePropertyPaymentRequest](../../pkg/models/operations/createpropertypaymentrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.CreatePropertyPaymentResponse](../../pkg/models/operations/createpropertypaymentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreatePropertyProspect

Creates a PropertyProspect. Provide the unified PropertyProspect fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyProspect.

### Example Usage

<!-- UsageSnippet language="go" operationID="createPropertyProspect" method="post" path="/property/{connection_id}/prospect" example="property_prospect" -->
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

    res, err := s.Property.CreatePropertyProspect(ctx, operations.CreatePropertyProspectRequest{
        PropertyProspect: shared.PropertyProspect{
            CreatedAt: types.MustNewTimeFromString("2020-10-31T22:28:29.008Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            DesiredMoveInAt: types.MustNewTimeFromString("2024-01-28T11:44:15.995Z"),
            Emails: []shared.PropertyEmail{
                shared.PropertyEmail{
                    Email: "kristian.howe@outlook.com",
                    Type: shared.PropertyEmailTypeHome.ToPointer(),
                },
            },
            FirstName: unifiedgosdk.Pointer("Kristian"),
            ID: unifiedgosdk.Pointer("7ec43368-d69e-404c-bf75-adcd1994ee7a"),
            LastName: unifiedgosdk.Pointer("Howe"),
            MaxRentAmount: unifiedgosdk.Pointer[float64](1113.0),
            Metadata: []shared.PropertyMetadata{},
            Name: unifiedgosdk.Pointer("Kristian Howe"),
            Source: unifiedgosdk.Pointer("Walk-in"),
            Status: shared.PropertyProspectStatusLeased.ToPointer(),
            Telephones: []shared.PropertyTelephone{
                shared.PropertyTelephone{
                    Telephone: "+12616412510",
                    Type: shared.PropertyTelephoneTypeMobile.ToPointer(),
                },
            },
            UpdatedAt: types.MustNewTimeFromString("2026-11-20T14:04:56.339Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyProspect != nil {
        switch res.PropertyProspect.Mapped.Type {
            case shared.PropertyProspectMappedTypeMapOfAny:
                // res.PropertyProspect.Mapped.MapOfAny is populated
            case shared.PropertyProspectMappedTypeStr:
                // res.PropertyProspect.Mapped.Str is populated
            case shared.PropertyProspectMappedTypeNumber:
                // res.PropertyProspect.Mapped.Number is populated
            case shared.PropertyProspectMappedTypeBoolean:
                // res.PropertyProspect.Mapped.Boolean is populated
            case shared.PropertyProspectMappedTypeArrayOfPropertyProspect5:
                // res.PropertyProspect.Mapped.ArrayOfPropertyProspect5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.CreatePropertyProspectRequest](../../pkg/models/operations/createpropertyprospectrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.CreatePropertyProspectResponse](../../pkg/models/operations/createpropertyprospectresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreatePropertyQuote

Creates a PropertyQuote. Provide the unified PropertyQuote fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyQuote.

### Example Usage

<!-- UsageSnippet language="go" operationID="createPropertyQuote" method="post" path="/property/{connection_id}/quote" example="property_quote" -->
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

    res, err := s.Property.CreatePropertyQuote(ctx, operations.CreatePropertyQuoteRequest{
        PropertyQuote: shared.PropertyQuote{
            Adults: unifiedgosdk.Pointer[float64](1.0),
            Children: unifiedgosdk.Pointer[float64](1.0),
            CreatedAt: types.MustNewTimeFromString("2020-12-18T19:14:11.415Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            DepositAmount: unifiedgosdk.Pointer[float64](594.54),
            EndAt: types.MustNewTimeFromString("2027-01-09"),
            Guests: unifiedgosdk.Pointer[float64](2.0),
            ID: unifiedgosdk.Pointer("6c3351bb-7a44-4a37-9f4e-42e126f1e0d5"),
            LineItems: []shared.PropertyLineitem{
                shared.PropertyLineitem{
                    Amount: unifiedgosdk.Pointer[float64](1665.0),
                    Description: unifiedgosdk.Pointer("9 nights"),
                    IsMandatory: unifiedgosdk.Pointer(true),
                    Name: unifiedgosdk.Pointer("Accommodation"),
                    Type: shared.PropertyLineitemTypeBase.ToPointer(),
                },
                shared.PropertyLineitem{
                    Amount: unifiedgosdk.Pointer[float64](117.0),
                    IsMandatory: unifiedgosdk.Pointer(true),
                    Name: unifiedgosdk.Pointer("Cleaning fee"),
                    Type: shared.PropertyLineitemTypeFee.ToPointer(),
                },
                shared.PropertyLineitem{
                    Amount: unifiedgosdk.Pointer[float64](199.8),
                    IsMandatory: unifiedgosdk.Pointer(true),
                    Name: unifiedgosdk.Pointer("Lodging tax"),
                    Type: shared.PropertyLineitemTypeTax.ToPointer(),
                },
            },
            StartAt: types.MustNewTimeFromString("2026-12-31"),
            TotalAmount: unifiedgosdk.Pointer[float64](1981.8),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyQuote != nil {
        switch res.PropertyQuote.Mapped.Type {
            case shared.PropertyQuoteMappedTypeMapOfAny:
                // res.PropertyQuote.Mapped.MapOfAny is populated
            case shared.PropertyQuoteMappedTypeStr:
                // res.PropertyQuote.Mapped.Str is populated
            case shared.PropertyQuoteMappedTypeNumber:
                // res.PropertyQuote.Mapped.Number is populated
            case shared.PropertyQuoteMappedTypeBoolean:
                // res.PropertyQuote.Mapped.Boolean is populated
            case shared.PropertyQuoteMappedTypeArrayOfPropertyQuote5:
                // res.PropertyQuote.Mapped.ArrayOfPropertyQuote5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.CreatePropertyQuoteRequest](../../pkg/models/operations/createpropertyquoterequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.CreatePropertyQuoteResponse](../../pkg/models/operations/createpropertyquoteresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreatePropertyReservation

Creates a PropertyReservation. Provide the unified PropertyReservation fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyReservation.

### Example Usage

<!-- UsageSnippet language="go" operationID="createPropertyReservation" method="post" path="/property/{connection_id}/reservation" example="property_reservation" -->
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

    res, err := s.Property.CreatePropertyReservation(ctx, operations.CreatePropertyReservationRequest{
        PropertyReservation: shared.PropertyReservation{
            Adults: unifiedgosdk.Pointer[float64](4.0),
            BalanceAmount: unifiedgosdk.Pointer[float64](2181.6),
            Children: unifiedgosdk.Pointer[float64](2.0),
            ConfirmationCode: unifiedgosdk.Pointer("TDDQ88ZYCY"),
            CreatedAt: types.MustNewTimeFromString("2022-06-03T01:40:03.655Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            EndAt: types.MustNewTimeFromString("2022-10-06T17:17:08.838Z"),
            EstimatedDepartureTime: unifiedgosdk.Pointer("10:00"),
            GuestEmail: unifiedgosdk.Pointer("mariam.metz@hotmail.com"),
            GuestName: unifiedgosdk.Pointer("Mariam Metz"),
            Guests: unifiedgosdk.Pointer[float64](6.0),
            ID: unifiedgosdk.Pointer("1d7fba68-6c18-43bf-b0b8-5cd2f3eedc6a"),
            LineItems: []shared.PropertyLineitem{
                shared.PropertyLineitem{
                    Amount: unifiedgosdk.Pointer[float64](1980.0),
                    Description: unifiedgosdk.Pointer("11 nights"),
                    IsMandatory: unifiedgosdk.Pointer(true),
                    Name: unifiedgosdk.Pointer("Accommodation"),
                    Type: shared.PropertyLineitemTypeBase.ToPointer(),
                },
                shared.PropertyLineitem{
                    Amount: unifiedgosdk.Pointer[float64](162.0),
                    IsMandatory: unifiedgosdk.Pointer(true),
                    Name: unifiedgosdk.Pointer("Cleaning fee"),
                    Type: shared.PropertyLineitemTypeFee.ToPointer(),
                },
                shared.PropertyLineitem{
                    Amount: unifiedgosdk.Pointer[float64](237.6),
                    IsMandatory: unifiedgosdk.Pointer(true),
                    Name: unifiedgosdk.Pointer("Lodging tax"),
                    Type: shared.PropertyLineitemTypeTax.ToPointer(),
                },
                shared.PropertyLineitem{
                    Amount: unifiedgosdk.Pointer[float64](-198.0),
                    IsMandatory: unifiedgosdk.Pointer(false),
                    Name: unifiedgosdk.Pointer("Weekly discount"),
                    Type: shared.PropertyLineitemTypeDiscount.ToPointer(),
                },
            },
            Metadata: []shared.PropertyMetadata{},
            Nights: unifiedgosdk.Pointer[float64](11.0),
            Notes: unifiedgosdk.Pointer("Volva quas trepide vae earum temptatio tertius dedico adfectus veniam."),
            PaidAmount: unifiedgosdk.Pointer[float64](0.0),
            Pets: unifiedgosdk.Pointer[float64](1.0),
            Source: unifiedgosdk.Pointer("Vrbo"),
            StartAt: types.MustNewTimeFromString("2022-09-25T17:17:08.838Z"),
            Status: shared.PropertyReservationStatusPending.ToPointer(),
            TotalAmount: unifiedgosdk.Pointer[float64](2181.6),
            UpdatedAt: types.MustNewTimeFromString("2022-11-22T07:48:27.611Z"),
            WebURL: unifiedgosdk.Pointer("https://winged-lox.name/"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyReservation != nil {
        switch res.PropertyReservation.Mapped.Type {
            case shared.PropertyReservationMappedTypeMapOfAny:
                // res.PropertyReservation.Mapped.MapOfAny is populated
            case shared.PropertyReservationMappedTypeStr:
                // res.PropertyReservation.Mapped.Str is populated
            case shared.PropertyReservationMappedTypeNumber:
                // res.PropertyReservation.Mapped.Number is populated
            case shared.PropertyReservationMappedTypeBoolean:
                // res.PropertyReservation.Mapped.Boolean is populated
            case shared.PropertyReservationMappedTypeArrayOfPropertyReservation5:
                // res.PropertyReservation.Mapped.ArrayOfPropertyReservation5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                      | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                                          | :heavy_check_mark:                                                                                             | The context to use for the request.                                                                            |
| `request`                                                                                                      | [operations.CreatePropertyReservationRequest](../../pkg/models/operations/createpropertyreservationrequest.md) | :heavy_check_mark:                                                                                             | The request object to use for the request.                                                                     |
| `opts`                                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                                   | :heavy_minus_sign:                                                                                             | The options for this request.                                                                                  |

### Response

**[*operations.CreatePropertyReservationResponse](../../pkg/models/operations/createpropertyreservationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreatePropertyResident

Creates a PropertyResident. Provide the unified PropertyResident fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyResident.

### Example Usage

<!-- UsageSnippet language="go" operationID="createPropertyResident" method="post" path="/property/{connection_id}/resident" example="property_resident" -->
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

    res, err := s.Property.CreatePropertyResident(ctx, operations.CreatePropertyResidentRequest{
        PropertyResident: shared.PropertyResident{
            BalanceAmount: unifiedgosdk.Pointer[float64](1150.0),
            CreatedAt: types.MustNewTimeFromString("2020-07-09T03:49:17.269Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            Emails: []shared.PropertyEmail{
                shared.PropertyEmail{
                    Email: "sallie.daniel@hotmail.com",
                    Type: shared.PropertyEmailTypeHome.ToPointer(),
                },
            },
            FirstName: unifiedgosdk.Pointer("Sallie"),
            ID: unifiedgosdk.Pointer("59d82bb8-0b14-4253-8d6a-0756dcefbe30"),
            LastName: unifiedgosdk.Pointer("Daniel"),
            Metadata: []shared.PropertyMetadata{},
            MoveInAt: types.MustNewTimeFromString("2022-12-15T17:17:10.101Z"),
            Name: unifiedgosdk.Pointer("Sallie Daniel"),
            Notes: unifiedgosdk.Pointer("Ait canto arguo optio ventus adiuvo odio abeo."),
            Status: shared.PropertyResidentStatusOther.ToPointer(),
            Telephones: []shared.PropertyTelephone{
                shared.PropertyTelephone{
                    Telephone: "+13365370073",
                    Type: shared.PropertyTelephoneTypeMobile.ToPointer(),
                },
            },
            Type: shared.PropertyResidentTypeCoResident.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2022-01-02T08:07:55.232Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyResident != nil {
        switch res.PropertyResident.Mapped.Type {
            case shared.PropertyResidentMappedTypeMapOfAny:
                // res.PropertyResident.Mapped.MapOfAny is populated
            case shared.PropertyResidentMappedTypeStr:
                // res.PropertyResident.Mapped.Str is populated
            case shared.PropertyResidentMappedTypeNumber:
                // res.PropertyResident.Mapped.Number is populated
            case shared.PropertyResidentMappedTypeBoolean:
                // res.PropertyResident.Mapped.Boolean is populated
            case shared.PropertyResidentMappedTypeArrayOfPropertyResident5:
                // res.PropertyResident.Mapped.ArrayOfPropertyResident5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.CreatePropertyResidentRequest](../../pkg/models/operations/createpropertyresidentrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.CreatePropertyResidentResponse](../../pkg/models/operations/createpropertyresidentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreatePropertyUnit

Creates a PropertyUnit. Provide the unified PropertyUnit fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyUnit.

### Example Usage

<!-- UsageSnippet language="go" operationID="createPropertyUnit" method="post" path="/property/{connection_id}/unit" example="property_unit" -->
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

    res, err := s.Property.CreatePropertyUnit(ctx, operations.CreatePropertyUnitRequest{
        PropertyUnit: shared.PropertyUnit{
            Amenities: []string{
                "Dishwasher",
                "In-unit laundry",
                "Balcony",
            },
            Bathrooms: unifiedgosdk.Pointer[float64](3.0),
            Bedrooms: unifiedgosdk.Pointer[float64](2.0),
            CreatedAt: types.MustNewTimeFromString("2022-05-30T23:01:41.452Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            Description: unifiedgosdk.Pointer("Conqueror optio vix fuga voveo."),
            Floor: unifiedgosdk.Pointer("2"),
            ID: unifiedgosdk.Pointer("78e886ff-4291-49f1-b209-0f5d51028826"),
            ImageUrls: []string{},
            IsAvailable: unifiedgosdk.Pointer(false),
            MarketRentAmount: unifiedgosdk.Pointer[float64](3829.0),
            Metadata: []shared.PropertyMetadata{},
            Name: unifiedgosdk.Pointer("1946"),
            SquareFeet: unifiedgosdk.Pointer[float64](598.0),
            Status: shared.PropertyUnitStatusUnavailable.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-04-29T11:39:27.216Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyUnit != nil {
        switch res.PropertyUnit.Mapped.Type {
            case shared.PropertyUnitMappedTypeMapOfAny:
                // res.PropertyUnit.Mapped.MapOfAny is populated
            case shared.PropertyUnitMappedTypeStr:
                // res.PropertyUnit.Mapped.Str is populated
            case shared.PropertyUnitMappedTypeNumber:
                // res.PropertyUnit.Mapped.Number is populated
            case shared.PropertyUnitMappedTypeBoolean:
                // res.PropertyUnit.Mapped.Boolean is populated
            case shared.PropertyUnitMappedTypeArrayOfPropertyUnit5:
                // res.PropertyUnit.Mapped.ArrayOfPropertyUnit5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.CreatePropertyUnitRequest](../../pkg/models/operations/createpropertyunitrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.CreatePropertyUnitResponse](../../pkg/models/operations/createpropertyunitresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreatePropertyWorkorder

Creates a PropertyWorkorder. Provide the unified PropertyWorkorder fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyWorkorder.

### Example Usage

<!-- UsageSnippet language="go" operationID="createPropertyWorkorder" method="post" path="/property/{connection_id}/workorder" example="property_workorder" -->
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

    res, err := s.Property.CreatePropertyWorkorder(ctx, operations.CreatePropertyWorkorderRequest{
        PropertyWorkorder: shared.PropertyWorkorder{
            Category: unifiedgosdk.Pointer("General"),
            CompletedAt: types.MustNewTimeFromString("2021-12-17T02:01:33.368Z"),
            CostAmount: unifiedgosdk.Pointer[float64](1363.0),
            CreatedAt: types.MustNewTimeFromString("2020-02-29T13:01:14.602Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            Description: unifiedgosdk.Pointer("Substantia confido accommodo verumtamen valetudo numquam."),
            DueAt: types.MustNewTimeFromString("2024-01-05T21:50:39.334Z"),
            ID: unifiedgosdk.Pointer("7a6bf3a7-7577-4f74-897e-e6a01cd65736"),
            IsEntryPermitted: unifiedgosdk.Pointer(false),
            Metadata: []shared.PropertyMetadata{},
            Name: unifiedgosdk.Pointer("Broken dishwasher"),
            Priority: shared.PriorityHigh.ToPointer(),
            ScheduledAt: types.MustNewTimeFromString("2024-01-02T03:43:37.840Z"),
            Status: shared.PropertyWorkorderStatusCompleted.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2020-11-29T15:37:04.378Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyWorkorder != nil {
        switch res.PropertyWorkorder.Mapped.Type {
            case shared.PropertyWorkorderMappedTypeMapOfAny:
                // res.PropertyWorkorder.Mapped.MapOfAny is populated
            case shared.PropertyWorkorderMappedTypeStr:
                // res.PropertyWorkorder.Mapped.Str is populated
            case shared.PropertyWorkorderMappedTypeNumber:
                // res.PropertyWorkorder.Mapped.Number is populated
            case shared.PropertyWorkorderMappedTypeBoolean:
                // res.PropertyWorkorder.Mapped.Boolean is populated
            case shared.PropertyWorkorderMappedTypeArrayOfPropertyWorkorder5:
                // res.PropertyWorkorder.Mapped.ArrayOfPropertyWorkorder5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                      | :heavy_check_mark:                                                                                         | The context to use for the request.                                                                        |
| `request`                                                                                                  | [operations.CreatePropertyWorkorderRequest](../../pkg/models/operations/createpropertyworkorderrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.CreatePropertyWorkorderResponse](../../pkg/models/operations/createpropertyworkorderresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetAnalyticsProperty

Retrieves a single AnalyticsProperty by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getAnalyticsProperty" method="get" path="/analytics/{connection_id}/property/{id}" -->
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

    res, err := s.Property.GetAnalyticsProperty(ctx, operations.GetAnalyticsPropertyRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AnalyticsProperty != nil {
        switch res.AnalyticsProperty.Mapped.Type {
            case shared.AnalyticsPropertyMappedTypeMapOfAny:
                // res.AnalyticsProperty.Mapped.MapOfAny is populated
            case shared.AnalyticsPropertyMappedTypeStr:
                // res.AnalyticsProperty.Mapped.Str is populated
            case shared.AnalyticsPropertyMappedTypeNumber:
                // res.AnalyticsProperty.Mapped.Number is populated
            case shared.AnalyticsPropertyMappedTypeBoolean:
                // res.AnalyticsProperty.Mapped.Boolean is populated
            case shared.AnalyticsPropertyMappedTypeArrayOfAnalyticsProperty5:
                // res.AnalyticsProperty.Mapped.ArrayOfAnalyticsProperty5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.GetAnalyticsPropertyRequest](../../pkg/models/operations/getanalyticspropertyrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.GetAnalyticsPropertyResponse](../../pkg/models/operations/getanalyticspropertyresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetPropertyBuilding

Retrieves a single PropertyBuilding by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getPropertyBuilding" method="get" path="/property/{connection_id}/building/{id}" -->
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

    res, err := s.Property.GetPropertyBuilding(ctx, operations.GetPropertyBuildingRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyBuilding != nil {
        switch res.PropertyBuilding.Mapped.Type {
            case shared.PropertyBuildingMappedTypeMapOfAny:
                // res.PropertyBuilding.Mapped.MapOfAny is populated
            case shared.PropertyBuildingMappedTypeStr:
                // res.PropertyBuilding.Mapped.Str is populated
            case shared.PropertyBuildingMappedTypeNumber:
                // res.PropertyBuilding.Mapped.Number is populated
            case shared.PropertyBuildingMappedTypeBoolean:
                // res.PropertyBuilding.Mapped.Boolean is populated
            case shared.PropertyBuildingMappedTypeArrayOfPropertyBuilding5:
                // res.PropertyBuilding.Mapped.ArrayOfPropertyBuilding5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.GetPropertyBuildingRequest](../../pkg/models/operations/getpropertybuildingrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.GetPropertyBuildingResponse](../../pkg/models/operations/getpropertybuildingresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetPropertyCharge

Retrieves a single PropertyCharge by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getPropertyCharge" method="get" path="/property/{connection_id}/charge/{id}" -->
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

    res, err := s.Property.GetPropertyCharge(ctx, operations.GetPropertyChargeRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyCharge != nil {
        switch res.PropertyCharge.Mapped.Type {
            case shared.PropertyChargeMappedTypeMapOfAny:
                // res.PropertyCharge.Mapped.MapOfAny is populated
            case shared.PropertyChargeMappedTypeStr:
                // res.PropertyCharge.Mapped.Str is populated
            case shared.PropertyChargeMappedTypeNumber:
                // res.PropertyCharge.Mapped.Number is populated
            case shared.PropertyChargeMappedTypeBoolean:
                // res.PropertyCharge.Mapped.Boolean is populated
            case shared.PropertyChargeMappedTypeArrayOfPropertyCharge5:
                // res.PropertyCharge.Mapped.ArrayOfPropertyCharge5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.GetPropertyChargeRequest](../../pkg/models/operations/getpropertychargerequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.GetPropertyChargeResponse](../../pkg/models/operations/getpropertychargeresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetPropertyConversation

Retrieves a single PropertyConversation by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getPropertyConversation" method="get" path="/property/{connection_id}/conversation/{id}" -->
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

    res, err := s.Property.GetPropertyConversation(ctx, operations.GetPropertyConversationRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyConversation != nil {
        switch res.PropertyConversation.Mapped.Type {
            case shared.PropertyConversationMappedTypeMapOfAny:
                // res.PropertyConversation.Mapped.MapOfAny is populated
            case shared.PropertyConversationMappedTypeStr:
                // res.PropertyConversation.Mapped.Str is populated
            case shared.PropertyConversationMappedTypeNumber:
                // res.PropertyConversation.Mapped.Number is populated
            case shared.PropertyConversationMappedTypeBoolean:
                // res.PropertyConversation.Mapped.Boolean is populated
            case shared.PropertyConversationMappedTypeArrayOfPropertyConversation5:
                // res.PropertyConversation.Mapped.ArrayOfPropertyConversation5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                      | :heavy_check_mark:                                                                                         | The context to use for the request.                                                                        |
| `request`                                                                                                  | [operations.GetPropertyConversationRequest](../../pkg/models/operations/getpropertyconversationrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.GetPropertyConversationResponse](../../pkg/models/operations/getpropertyconversationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetPropertyGuest

Retrieves a single PropertyGuest by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getPropertyGuest" method="get" path="/property/{connection_id}/guest/{id}" -->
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

    res, err := s.Property.GetPropertyGuest(ctx, operations.GetPropertyGuestRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyGuest != nil {
        switch res.PropertyGuest.Mapped.Type {
            case shared.PropertyGuestMappedTypeMapOfAny:
                // res.PropertyGuest.Mapped.MapOfAny is populated
            case shared.PropertyGuestMappedTypeStr:
                // res.PropertyGuest.Mapped.Str is populated
            case shared.PropertyGuestMappedTypeNumber:
                // res.PropertyGuest.Mapped.Number is populated
            case shared.PropertyGuestMappedTypeBoolean:
                // res.PropertyGuest.Mapped.Boolean is populated
            case shared.PropertyGuestMappedTypeArrayOfPropertyGuest5:
                // res.PropertyGuest.Mapped.ArrayOfPropertyGuest5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.GetPropertyGuestRequest](../../pkg/models/operations/getpropertyguestrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.GetPropertyGuestResponse](../../pkg/models/operations/getpropertyguestresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetPropertyLease

Retrieves a single PropertyLease by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getPropertyLease" method="get" path="/property/{connection_id}/lease/{id}" -->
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

    res, err := s.Property.GetPropertyLease(ctx, operations.GetPropertyLeaseRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyLease != nil {
        switch res.PropertyLease.Mapped.Type {
            case shared.PropertyLeaseMappedTypeMapOfAny:
                // res.PropertyLease.Mapped.MapOfAny is populated
            case shared.PropertyLeaseMappedTypeStr:
                // res.PropertyLease.Mapped.Str is populated
            case shared.PropertyLeaseMappedTypeNumber:
                // res.PropertyLease.Mapped.Number is populated
            case shared.PropertyLeaseMappedTypeBoolean:
                // res.PropertyLease.Mapped.Boolean is populated
            case shared.PropertyLeaseMappedTypeArrayOfPropertyLease5:
                // res.PropertyLease.Mapped.ArrayOfPropertyLease5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.GetPropertyLeaseRequest](../../pkg/models/operations/getpropertyleaserequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.GetPropertyLeaseResponse](../../pkg/models/operations/getpropertyleaseresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetPropertyListing

Retrieves a single PropertyListing by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getPropertyListing" method="get" path="/property/{connection_id}/listing/{id}" -->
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

    res, err := s.Property.GetPropertyListing(ctx, operations.GetPropertyListingRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyListing != nil {
        switch res.PropertyListing.Mapped.Type {
            case shared.PropertyListingMappedTypeMapOfAny:
                // res.PropertyListing.Mapped.MapOfAny is populated
            case shared.PropertyListingMappedTypeStr:
                // res.PropertyListing.Mapped.Str is populated
            case shared.PropertyListingMappedTypeNumber:
                // res.PropertyListing.Mapped.Number is populated
            case shared.PropertyListingMappedTypeBoolean:
                // res.PropertyListing.Mapped.Boolean is populated
            case shared.PropertyListingMappedTypeArrayOfPropertyListing5:
                // res.PropertyListing.Mapped.ArrayOfPropertyListing5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.GetPropertyListingRequest](../../pkg/models/operations/getpropertylistingrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.GetPropertyListingResponse](../../pkg/models/operations/getpropertylistingresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetPropertyPayment

Retrieves a single PropertyPayment by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getPropertyPayment" method="get" path="/property/{connection_id}/payment/{id}" -->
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

    res, err := s.Property.GetPropertyPayment(ctx, operations.GetPropertyPaymentRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyPayment != nil {
        switch res.PropertyPayment.Mapped.Type {
            case shared.PropertyPaymentMappedTypeMapOfAny:
                // res.PropertyPayment.Mapped.MapOfAny is populated
            case shared.PropertyPaymentMappedTypeStr:
                // res.PropertyPayment.Mapped.Str is populated
            case shared.PropertyPaymentMappedTypeNumber:
                // res.PropertyPayment.Mapped.Number is populated
            case shared.PropertyPaymentMappedTypeBoolean:
                // res.PropertyPayment.Mapped.Boolean is populated
            case shared.PropertyPaymentMappedTypeArrayOfPropertyPayment5:
                // res.PropertyPayment.Mapped.ArrayOfPropertyPayment5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.GetPropertyPaymentRequest](../../pkg/models/operations/getpropertypaymentrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.GetPropertyPaymentResponse](../../pkg/models/operations/getpropertypaymentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetPropertyProspect

Retrieves a single PropertyProspect by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getPropertyProspect" method="get" path="/property/{connection_id}/prospect/{id}" -->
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

    res, err := s.Property.GetPropertyProspect(ctx, operations.GetPropertyProspectRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyProspect != nil {
        switch res.PropertyProspect.Mapped.Type {
            case shared.PropertyProspectMappedTypeMapOfAny:
                // res.PropertyProspect.Mapped.MapOfAny is populated
            case shared.PropertyProspectMappedTypeStr:
                // res.PropertyProspect.Mapped.Str is populated
            case shared.PropertyProspectMappedTypeNumber:
                // res.PropertyProspect.Mapped.Number is populated
            case shared.PropertyProspectMappedTypeBoolean:
                // res.PropertyProspect.Mapped.Boolean is populated
            case shared.PropertyProspectMappedTypeArrayOfPropertyProspect5:
                // res.PropertyProspect.Mapped.ArrayOfPropertyProspect5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.GetPropertyProspectRequest](../../pkg/models/operations/getpropertyprospectrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.GetPropertyProspectResponse](../../pkg/models/operations/getpropertyprospectresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetPropertyRateplan

Retrieves a single PropertyRateplan by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getPropertyRateplan" method="get" path="/property/{connection_id}/rateplan/{id}" -->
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

    res, err := s.Property.GetPropertyRateplan(ctx, operations.GetPropertyRateplanRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyRateplan != nil {
        switch res.PropertyRateplan.Mapped.Type {
            case shared.PropertyRateplanMappedTypeMapOfAny:
                // res.PropertyRateplan.Mapped.MapOfAny is populated
            case shared.PropertyRateplanMappedTypeStr:
                // res.PropertyRateplan.Mapped.Str is populated
            case shared.PropertyRateplanMappedTypeNumber:
                // res.PropertyRateplan.Mapped.Number is populated
            case shared.PropertyRateplanMappedTypeBoolean:
                // res.PropertyRateplan.Mapped.Boolean is populated
            case shared.PropertyRateplanMappedTypeArrayOfPropertyRateplan5:
                // res.PropertyRateplan.Mapped.ArrayOfPropertyRateplan5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.GetPropertyRateplanRequest](../../pkg/models/operations/getpropertyrateplanrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.GetPropertyRateplanResponse](../../pkg/models/operations/getpropertyrateplanresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetPropertyReservation

Retrieves a single PropertyReservation by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getPropertyReservation" method="get" path="/property/{connection_id}/reservation/{id}" -->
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

    res, err := s.Property.GetPropertyReservation(ctx, operations.GetPropertyReservationRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyReservation != nil {
        switch res.PropertyReservation.Mapped.Type {
            case shared.PropertyReservationMappedTypeMapOfAny:
                // res.PropertyReservation.Mapped.MapOfAny is populated
            case shared.PropertyReservationMappedTypeStr:
                // res.PropertyReservation.Mapped.Str is populated
            case shared.PropertyReservationMappedTypeNumber:
                // res.PropertyReservation.Mapped.Number is populated
            case shared.PropertyReservationMappedTypeBoolean:
                // res.PropertyReservation.Mapped.Boolean is populated
            case shared.PropertyReservationMappedTypeArrayOfPropertyReservation5:
                // res.PropertyReservation.Mapped.ArrayOfPropertyReservation5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.GetPropertyReservationRequest](../../pkg/models/operations/getpropertyreservationrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.GetPropertyReservationResponse](../../pkg/models/operations/getpropertyreservationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetPropertyResident

Retrieves a single PropertyResident by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getPropertyResident" method="get" path="/property/{connection_id}/resident/{id}" -->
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

    res, err := s.Property.GetPropertyResident(ctx, operations.GetPropertyResidentRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyResident != nil {
        switch res.PropertyResident.Mapped.Type {
            case shared.PropertyResidentMappedTypeMapOfAny:
                // res.PropertyResident.Mapped.MapOfAny is populated
            case shared.PropertyResidentMappedTypeStr:
                // res.PropertyResident.Mapped.Str is populated
            case shared.PropertyResidentMappedTypeNumber:
                // res.PropertyResident.Mapped.Number is populated
            case shared.PropertyResidentMappedTypeBoolean:
                // res.PropertyResident.Mapped.Boolean is populated
            case shared.PropertyResidentMappedTypeArrayOfPropertyResident5:
                // res.PropertyResident.Mapped.ArrayOfPropertyResident5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.GetPropertyResidentRequest](../../pkg/models/operations/getpropertyresidentrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.GetPropertyResidentResponse](../../pkg/models/operations/getpropertyresidentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetPropertyReview

Retrieves a single PropertyReview by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getPropertyReview" method="get" path="/property/{connection_id}/review/{id}" -->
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

    res, err := s.Property.GetPropertyReview(ctx, operations.GetPropertyReviewRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyReview != nil {
        switch res.PropertyReview.Mapped.Type {
            case shared.PropertyReviewMappedTypeMapOfAny:
                // res.PropertyReview.Mapped.MapOfAny is populated
            case shared.PropertyReviewMappedTypeStr:
                // res.PropertyReview.Mapped.Str is populated
            case shared.PropertyReviewMappedTypeNumber:
                // res.PropertyReview.Mapped.Number is populated
            case shared.PropertyReviewMappedTypeBoolean:
                // res.PropertyReview.Mapped.Boolean is populated
            case shared.PropertyReviewMappedTypeArrayOfPropertyReview5:
                // res.PropertyReview.Mapped.ArrayOfPropertyReview5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.GetPropertyReviewRequest](../../pkg/models/operations/getpropertyreviewrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.GetPropertyReviewResponse](../../pkg/models/operations/getpropertyreviewresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetPropertyUnit

Retrieves a single PropertyUnit by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getPropertyUnit" method="get" path="/property/{connection_id}/unit/{id}" -->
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

    res, err := s.Property.GetPropertyUnit(ctx, operations.GetPropertyUnitRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyUnit != nil {
        switch res.PropertyUnit.Mapped.Type {
            case shared.PropertyUnitMappedTypeMapOfAny:
                // res.PropertyUnit.Mapped.MapOfAny is populated
            case shared.PropertyUnitMappedTypeStr:
                // res.PropertyUnit.Mapped.Str is populated
            case shared.PropertyUnitMappedTypeNumber:
                // res.PropertyUnit.Mapped.Number is populated
            case shared.PropertyUnitMappedTypeBoolean:
                // res.PropertyUnit.Mapped.Boolean is populated
            case shared.PropertyUnitMappedTypeArrayOfPropertyUnit5:
                // res.PropertyUnit.Mapped.ArrayOfPropertyUnit5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.GetPropertyUnitRequest](../../pkg/models/operations/getpropertyunitrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.GetPropertyUnitResponse](../../pkg/models/operations/getpropertyunitresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetPropertyUnittype

Retrieves a single PropertyUnittype by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getPropertyUnittype" method="get" path="/property/{connection_id}/unittype/{id}" -->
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

    res, err := s.Property.GetPropertyUnittype(ctx, operations.GetPropertyUnittypeRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyUnittype != nil {
        switch res.PropertyUnittype.Mapped.Type {
            case shared.PropertyUnittypeMappedTypeMapOfAny:
                // res.PropertyUnittype.Mapped.MapOfAny is populated
            case shared.PropertyUnittypeMappedTypeStr:
                // res.PropertyUnittype.Mapped.Str is populated
            case shared.PropertyUnittypeMappedTypeNumber:
                // res.PropertyUnittype.Mapped.Number is populated
            case shared.PropertyUnittypeMappedTypeBoolean:
                // res.PropertyUnittype.Mapped.Boolean is populated
            case shared.PropertyUnittypeMappedTypeArrayOfPropertyUnittype5:
                // res.PropertyUnittype.Mapped.ArrayOfPropertyUnittype5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.GetPropertyUnittypeRequest](../../pkg/models/operations/getpropertyunittyperequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.GetPropertyUnittypeResponse](../../pkg/models/operations/getpropertyunittyperesponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetPropertyWorkorder

Retrieves a single PropertyWorkorder by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getPropertyWorkorder" method="get" path="/property/{connection_id}/workorder/{id}" -->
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

    res, err := s.Property.GetPropertyWorkorder(ctx, operations.GetPropertyWorkorderRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyWorkorder != nil {
        switch res.PropertyWorkorder.Mapped.Type {
            case shared.PropertyWorkorderMappedTypeMapOfAny:
                // res.PropertyWorkorder.Mapped.MapOfAny is populated
            case shared.PropertyWorkorderMappedTypeStr:
                // res.PropertyWorkorder.Mapped.Str is populated
            case shared.PropertyWorkorderMappedTypeNumber:
                // res.PropertyWorkorder.Mapped.Number is populated
            case shared.PropertyWorkorderMappedTypeBoolean:
                // res.PropertyWorkorder.Mapped.Boolean is populated
            case shared.PropertyWorkorderMappedTypeArrayOfPropertyWorkorder5:
                // res.PropertyWorkorder.Mapped.ArrayOfPropertyWorkorder5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.GetPropertyWorkorderRequest](../../pkg/models/operations/getpropertyworkorderrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.GetPropertyWorkorderResponse](../../pkg/models/operations/getpropertyworkorderresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListAnalyticsProperties

Returns a list of AnalyticsProperties. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listAnalyticsProperties" method="get" path="/analytics/{connection_id}/property" -->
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

    res, err := s.Property.ListAnalyticsProperties(ctx, operations.ListAnalyticsPropertiesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AnalyticsProperties != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                      | :heavy_check_mark:                                                                                         | The context to use for the request.                                                                        |
| `request`                                                                                                  | [operations.ListAnalyticsPropertiesRequest](../../pkg/models/operations/listanalyticspropertiesrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.ListAnalyticsPropertiesResponse](../../pkg/models/operations/listanalyticspropertiesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListPropertyAvailabilities

Returns a list of PropertyAvailabilities. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listPropertyAvailabilities" method="get" path="/property/{connection_id}/availability" -->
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

    res, err := s.Property.ListPropertyAvailabilities(ctx, operations.ListPropertyAvailabilitiesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyAvailabilities != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                        | Type                                                                                                             | Required                                                                                                         | Description                                                                                                      |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                                            | :heavy_check_mark:                                                                                               | The context to use for the request.                                                                              |
| `request`                                                                                                        | [operations.ListPropertyAvailabilitiesRequest](../../pkg/models/operations/listpropertyavailabilitiesrequest.md) | :heavy_check_mark:                                                                                               | The request object to use for the request.                                                                       |
| `opts`                                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                                     | :heavy_minus_sign:                                                                                               | The options for this request.                                                                                    |

### Response

**[*operations.ListPropertyAvailabilitiesResponse](../../pkg/models/operations/listpropertyavailabilitiesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListPropertyBuildings

Returns a list of PropertyBuildings. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listPropertyBuildings" method="get" path="/property/{connection_id}/building" -->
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

    res, err := s.Property.ListPropertyBuildings(ctx, operations.ListPropertyBuildingsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyBuildings != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.ListPropertyBuildingsRequest](../../pkg/models/operations/listpropertybuildingsrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.ListPropertyBuildingsResponse](../../pkg/models/operations/listpropertybuildingsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListPropertyCharges

Returns a list of PropertyCharges. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listPropertyCharges" method="get" path="/property/{connection_id}/charge" -->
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

    res, err := s.Property.ListPropertyCharges(ctx, operations.ListPropertyChargesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyCharges != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.ListPropertyChargesRequest](../../pkg/models/operations/listpropertychargesrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.ListPropertyChargesResponse](../../pkg/models/operations/listpropertychargesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListPropertyConversations

Returns a list of PropertyConversations. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listPropertyConversations" method="get" path="/property/{connection_id}/conversation" -->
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

    res, err := s.Property.ListPropertyConversations(ctx, operations.ListPropertyConversationsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyConversations != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                      | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                                          | :heavy_check_mark:                                                                                             | The context to use for the request.                                                                            |
| `request`                                                                                                      | [operations.ListPropertyConversationsRequest](../../pkg/models/operations/listpropertyconversationsrequest.md) | :heavy_check_mark:                                                                                             | The request object to use for the request.                                                                     |
| `opts`                                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                                   | :heavy_minus_sign:                                                                                             | The options for this request.                                                                                  |

### Response

**[*operations.ListPropertyConversationsResponse](../../pkg/models/operations/listpropertyconversationsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListPropertyGuests

Returns a list of PropertyGuests. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listPropertyGuests" method="get" path="/property/{connection_id}/guest" -->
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

    res, err := s.Property.ListPropertyGuests(ctx, operations.ListPropertyGuestsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyGuests != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.ListPropertyGuestsRequest](../../pkg/models/operations/listpropertyguestsrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.ListPropertyGuestsResponse](../../pkg/models/operations/listpropertyguestsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListPropertyLeases

Returns a list of PropertyLeases. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listPropertyLeases" method="get" path="/property/{connection_id}/lease" -->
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

    res, err := s.Property.ListPropertyLeases(ctx, operations.ListPropertyLeasesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyLeases != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.ListPropertyLeasesRequest](../../pkg/models/operations/listpropertyleasesrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.ListPropertyLeasesResponse](../../pkg/models/operations/listpropertyleasesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListPropertyListings

Returns a list of PropertyListings. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listPropertyListings" method="get" path="/property/{connection_id}/listing" -->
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

    res, err := s.Property.ListPropertyListings(ctx, operations.ListPropertyListingsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyListings != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.ListPropertyListingsRequest](../../pkg/models/operations/listpropertylistingsrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.ListPropertyListingsResponse](../../pkg/models/operations/listpropertylistingsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListPropertyPayments

Returns a list of PropertyPayments. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listPropertyPayments" method="get" path="/property/{connection_id}/payment" -->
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

    res, err := s.Property.ListPropertyPayments(ctx, operations.ListPropertyPaymentsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyPayments != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.ListPropertyPaymentsRequest](../../pkg/models/operations/listpropertypaymentsrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.ListPropertyPaymentsResponse](../../pkg/models/operations/listpropertypaymentsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListPropertyProspects

Returns a list of PropertyProspects. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listPropertyProspects" method="get" path="/property/{connection_id}/prospect" -->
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

    res, err := s.Property.ListPropertyProspects(ctx, operations.ListPropertyProspectsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyProspects != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.ListPropertyProspectsRequest](../../pkg/models/operations/listpropertyprospectsrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.ListPropertyProspectsResponse](../../pkg/models/operations/listpropertyprospectsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListPropertyRateplans

Returns a list of PropertyRateplans. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listPropertyRateplans" method="get" path="/property/{connection_id}/rateplan" -->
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

    res, err := s.Property.ListPropertyRateplans(ctx, operations.ListPropertyRateplansRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyRateplans != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.ListPropertyRateplansRequest](../../pkg/models/operations/listpropertyrateplansrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.ListPropertyRateplansResponse](../../pkg/models/operations/listpropertyrateplansresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListPropertyReservations

Returns a list of PropertyReservations. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listPropertyReservations" method="get" path="/property/{connection_id}/reservation" -->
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

    res, err := s.Property.ListPropertyReservations(ctx, operations.ListPropertyReservationsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyReservations != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                    | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                                        | :heavy_check_mark:                                                                                           | The context to use for the request.                                                                          |
| `request`                                                                                                    | [operations.ListPropertyReservationsRequest](../../pkg/models/operations/listpropertyreservationsrequest.md) | :heavy_check_mark:                                                                                           | The request object to use for the request.                                                                   |
| `opts`                                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                                 | :heavy_minus_sign:                                                                                           | The options for this request.                                                                                |

### Response

**[*operations.ListPropertyReservationsResponse](../../pkg/models/operations/listpropertyreservationsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListPropertyResidents

Returns a list of PropertyResidents. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listPropertyResidents" method="get" path="/property/{connection_id}/resident" -->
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

    res, err := s.Property.ListPropertyResidents(ctx, operations.ListPropertyResidentsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyResidents != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.ListPropertyResidentsRequest](../../pkg/models/operations/listpropertyresidentsrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.ListPropertyResidentsResponse](../../pkg/models/operations/listpropertyresidentsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListPropertyReviews

Returns a list of PropertyReviews. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listPropertyReviews" method="get" path="/property/{connection_id}/review" -->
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

    res, err := s.Property.ListPropertyReviews(ctx, operations.ListPropertyReviewsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyReviews != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.ListPropertyReviewsRequest](../../pkg/models/operations/listpropertyreviewsrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.ListPropertyReviewsResponse](../../pkg/models/operations/listpropertyreviewsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListPropertyUnits

Returns a list of PropertyUnits. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listPropertyUnits" method="get" path="/property/{connection_id}/unit" -->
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

    res, err := s.Property.ListPropertyUnits(ctx, operations.ListPropertyUnitsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyUnits != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.ListPropertyUnitsRequest](../../pkg/models/operations/listpropertyunitsrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.ListPropertyUnitsResponse](../../pkg/models/operations/listpropertyunitsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListPropertyUnittypes

Returns a list of PropertyUnittypes. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listPropertyUnittypes" method="get" path="/property/{connection_id}/unittype" -->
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

    res, err := s.Property.ListPropertyUnittypes(ctx, operations.ListPropertyUnittypesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyUnittypes != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.ListPropertyUnittypesRequest](../../pkg/models/operations/listpropertyunittypesrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.ListPropertyUnittypesResponse](../../pkg/models/operations/listpropertyunittypesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListPropertyWorkorders

Returns a list of PropertyWorkorders. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listPropertyWorkorders" method="get" path="/property/{connection_id}/workorder" -->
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

    res, err := s.Property.ListPropertyWorkorders(ctx, operations.ListPropertyWorkordersRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyWorkorders != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.ListPropertyWorkordersRequest](../../pkg/models/operations/listpropertyworkordersrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.ListPropertyWorkordersResponse](../../pkg/models/operations/listpropertyworkordersresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchAnalyticsProperty

Updates the AnalyticsProperty identified by `id`. Provide the unified AnalyticsProperty fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchAnalyticsProperty" method="patch" path="/analytics/{connection_id}/property/{id}" example="analytics_property" -->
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

    res, err := s.Property.PatchAnalyticsProperty(ctx, operations.PatchAnalyticsPropertyRequest{
        AnalyticsProperty: shared.AnalyticsProperty{
            CreatedAt: types.MustNewTimeFromString("2021-09-05T19:04:58.430Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            ID: unifiedgosdk.Pointer("a08038a5-f85d-43ed-95fa-7e09ffb99bf8"),
            Name: unifiedgosdk.Pointer("Graham - Glover"),
            Timezone: unifiedgosdk.Pointer("UTC"),
            UpdatedAt: types.MustNewTimeFromString("2021-09-15T04:05:27.512Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AnalyticsProperty != nil {
        switch res.AnalyticsProperty.Mapped.Type {
            case shared.AnalyticsPropertyMappedTypeMapOfAny:
                // res.AnalyticsProperty.Mapped.MapOfAny is populated
            case shared.AnalyticsPropertyMappedTypeStr:
                // res.AnalyticsProperty.Mapped.Str is populated
            case shared.AnalyticsPropertyMappedTypeNumber:
                // res.AnalyticsProperty.Mapped.Number is populated
            case shared.AnalyticsPropertyMappedTypeBoolean:
                // res.AnalyticsProperty.Mapped.Boolean is populated
            case shared.AnalyticsPropertyMappedTypeArrayOfAnalyticsProperty5:
                // res.AnalyticsProperty.Mapped.ArrayOfAnalyticsProperty5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.PatchAnalyticsPropertyRequest](../../pkg/models/operations/patchanalyticspropertyrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.PatchAnalyticsPropertyResponse](../../pkg/models/operations/patchanalyticspropertyresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchPropertyBuilding

Updates the PropertyBuilding identified by `id`. Provide the unified PropertyBuilding fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchPropertyBuilding" method="patch" path="/property/{connection_id}/building/{id}" example="property_building" -->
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

    res, err := s.Property.PatchPropertyBuilding(ctx, operations.PatchPropertyBuildingRequest{
        PropertyBuilding: shared.PropertyBuilding{
            Address: &shared.PropertyPropertyBuildingAddress{
                Address1: unifiedgosdk.Pointer("29067 West Street"),
                City: unifiedgosdk.Pointer("West Noemy"),
                Country: unifiedgosdk.Pointer("United States"),
                CountryCode: unifiedgosdk.Pointer("US"),
                PostalCode: unifiedgosdk.Pointer("72912-3359"),
                Region: unifiedgosdk.Pointer("Arkansas"),
                RegionCode: unifiedgosdk.Pointer("NJ"),
            },
            CreatedAt: types.MustNewTimeFromString("2023-05-07T18:53:59.761Z"),
            Description: unifiedgosdk.Pointer("Auctus asporto deserunt uredo vae adsidue mollitia laboriosam temeritas cerno. Venustas maiores consectetur. Cito somnus provident."),
            Emails: []shared.PropertyEmail{
                shared.PropertyEmail{
                    Email: "Nathan_Walter@gmail.com",
                    Type: shared.PropertyEmailTypeWork.ToPointer(),
                },
            },
            ID: unifiedgosdk.Pointer("129b7c3d-7bea-4051-bcab-8b4ea77a0548"),
            ImageUrls: []string{
                "https://picsum.photos/seed/iKwTH/3933/54",
            },
            IsActive: unifiedgosdk.Pointer(false),
            Latitude: unifiedgosdk.Pointer[float64](-57.9167),
            Longitude: unifiedgosdk.Pointer[float64](167.1389),
            Metadata: []shared.PropertyMetadata{},
            Name: unifiedgosdk.Pointer("Murphy Ways Lofts"),
            Telephones: []shared.PropertyTelephone{
                shared.PropertyTelephone{
                    Telephone: "+19309710348",
                    Type: shared.PropertyTelephoneTypeWork.ToPointer(),
                },
            },
            Timezone: unifiedgosdk.Pointer("America/Los_Angeles"),
            Type: shared.PropertyBuildingTypeStudent.ToPointer(),
            UnitCount: unifiedgosdk.Pointer[float64](132.0),
            UpdatedAt: types.MustNewTimeFromString("2026-10-10T09:20:13.103Z"),
            YearBuilt: unifiedgosdk.Pointer[float64](1963.0),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyBuilding != nil {
        switch res.PropertyBuilding.Mapped.Type {
            case shared.PropertyBuildingMappedTypeMapOfAny:
                // res.PropertyBuilding.Mapped.MapOfAny is populated
            case shared.PropertyBuildingMappedTypeStr:
                // res.PropertyBuilding.Mapped.Str is populated
            case shared.PropertyBuildingMappedTypeNumber:
                // res.PropertyBuilding.Mapped.Number is populated
            case shared.PropertyBuildingMappedTypeBoolean:
                // res.PropertyBuilding.Mapped.Boolean is populated
            case shared.PropertyBuildingMappedTypeArrayOfPropertyBuilding5:
                // res.PropertyBuilding.Mapped.ArrayOfPropertyBuilding5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.PatchPropertyBuildingRequest](../../pkg/models/operations/patchpropertybuildingrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.PatchPropertyBuildingResponse](../../pkg/models/operations/patchpropertybuildingresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchPropertyCharge

Updates the PropertyCharge identified by `id`. Provide the unified PropertyCharge fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchPropertyCharge" method="patch" path="/property/{connection_id}/charge/{id}" example="property_charge" -->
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

    res, err := s.Property.PatchPropertyCharge(ctx, operations.PatchPropertyChargeRequest{
        PropertyCharge: shared.PropertyCharge{
            BalanceAmount: unifiedgosdk.Pointer[float64](2174.0),
            CreatedAt: types.MustNewTimeFromString("2020-02-13T15:06:35.052Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            DueAt: types.MustNewTimeFromString("2023-06-13T08:54:02.758Z"),
            ID: unifiedgosdk.Pointer("9a9722a3-c455-477b-979c-4a418b6448f9"),
            IsRecurring: unifiedgosdk.Pointer(true),
            Metadata: []shared.PropertyMetadata{},
            Name: unifiedgosdk.Pointer("Rent"),
            PostedAt: types.MustNewTimeFromString("2023-06-13T08:54:02.758Z"),
            TotalAmount: unifiedgosdk.Pointer[float64](2174.0),
            Type: shared.PropertyChargeTypeRent.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2021-08-09T13:34:54.586Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyCharge != nil {
        switch res.PropertyCharge.Mapped.Type {
            case shared.PropertyChargeMappedTypeMapOfAny:
                // res.PropertyCharge.Mapped.MapOfAny is populated
            case shared.PropertyChargeMappedTypeStr:
                // res.PropertyCharge.Mapped.Str is populated
            case shared.PropertyChargeMappedTypeNumber:
                // res.PropertyCharge.Mapped.Number is populated
            case shared.PropertyChargeMappedTypeBoolean:
                // res.PropertyCharge.Mapped.Boolean is populated
            case shared.PropertyChargeMappedTypeArrayOfPropertyCharge5:
                // res.PropertyCharge.Mapped.ArrayOfPropertyCharge5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.PatchPropertyChargeRequest](../../pkg/models/operations/patchpropertychargerequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.PatchPropertyChargeResponse](../../pkg/models/operations/patchpropertychargeresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchPropertyGuest

Updates the PropertyGuest identified by `id`. Provide the unified PropertyGuest fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchPropertyGuest" method="patch" path="/property/{connection_id}/guest/{id}" example="property_guest" -->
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

    res, err := s.Property.PatchPropertyGuest(ctx, operations.PatchPropertyGuestRequest{
        PropertyGuest: shared.PropertyGuest{
            Address: &shared.PropertyPropertyGuestAddress{
                Address1: unifiedgosdk.Pointer("5781 Jules Rest"),
                City: unifiedgosdk.Pointer("Brandiborough"),
                Country: unifiedgosdk.Pointer("Uruguay"),
                CountryCode: unifiedgosdk.Pointer("IS"),
                PostalCode: unifiedgosdk.Pointer("29167"),
                Region: unifiedgosdk.Pointer("Mississippi"),
            },
            CompanyName: unifiedgosdk.Pointer("Hettinger - Lockman"),
            CreatedAt: types.MustNewTimeFromString("2021-10-17T05:59:05.070Z"),
            Emails: []shared.PropertyEmail{
                shared.PropertyEmail{
                    Email: "ed.pacocha@icloud.com",
                    Type: shared.PropertyEmailTypeHome.ToPointer(),
                },
            },
            FirstName: unifiedgosdk.Pointer("Ed"),
            ID: unifiedgosdk.Pointer("db1dc1db-35cb-42cd-b9ac-a2ba534e648b"),
            ImageURL: unifiedgosdk.Pointer("https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/48.jpg"),
            Language: unifiedgosdk.Pointer("es"),
            LastName: unifiedgosdk.Pointer("Pacocha"),
            Metadata: []shared.PropertyMetadata{},
            Name: unifiedgosdk.Pointer("Ed Pacocha"),
            Nationality: unifiedgosdk.Pointer("AW"),
            Notes: unifiedgosdk.Pointer("Officia cinis corrumpo conspergo delibero contra bos repellat."),
            Telephones: []shared.PropertyTelephone{
                shared.PropertyTelephone{
                    Telephone: "+14843285877",
                    Type: shared.PropertyTelephoneTypeMobile.ToPointer(),
                },
            },
            UpdatedAt: types.MustNewTimeFromString("2025-08-14T11:19:48.806Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyGuest != nil {
        switch res.PropertyGuest.Mapped.Type {
            case shared.PropertyGuestMappedTypeMapOfAny:
                // res.PropertyGuest.Mapped.MapOfAny is populated
            case shared.PropertyGuestMappedTypeStr:
                // res.PropertyGuest.Mapped.Str is populated
            case shared.PropertyGuestMappedTypeNumber:
                // res.PropertyGuest.Mapped.Number is populated
            case shared.PropertyGuestMappedTypeBoolean:
                // res.PropertyGuest.Mapped.Boolean is populated
            case shared.PropertyGuestMappedTypeArrayOfPropertyGuest5:
                // res.PropertyGuest.Mapped.ArrayOfPropertyGuest5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.PatchPropertyGuestRequest](../../pkg/models/operations/patchpropertyguestrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.PatchPropertyGuestResponse](../../pkg/models/operations/patchpropertyguestresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchPropertyLease

Updates the PropertyLease identified by `id`. Provide the unified PropertyLease fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchPropertyLease" method="patch" path="/property/{connection_id}/lease/{id}" example="property_lease" -->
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

    res, err := s.Property.PatchPropertyLease(ctx, operations.PatchPropertyLeaseRequest{
        PropertyLease: shared.PropertyLease{
            BalanceAmount: unifiedgosdk.Pointer[float64](0.0),
            CreatedAt: types.MustNewTimeFromString("2023-06-18T17:26:45.443Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            EndAt: types.MustNewTimeFromString("2023-10-11T17:49:50.467Z"),
            ID: unifiedgosdk.Pointer("0e77e12f-5a4d-4c4d-9c14-fa5e7b3505e0"),
            IsMonthToMonth: unifiedgosdk.Pointer(true),
            Metadata: []shared.PropertyMetadata{},
            MoveInAt: types.MustNewTimeFromString("2022-10-11T17:49:50.467Z"),
            Notes: unifiedgosdk.Pointer("Ascisco aliquam vulariter brevis amissio."),
            RentAmount: unifiedgosdk.Pointer[float64](974.0),
            StartAt: types.MustNewTimeFromString("2022-10-11T17:49:50.467Z"),
            Status: shared.PropertyLeaseStatusActive.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-01-27T20:20:49.910Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyLease != nil {
        switch res.PropertyLease.Mapped.Type {
            case shared.PropertyLeaseMappedTypeMapOfAny:
                // res.PropertyLease.Mapped.MapOfAny is populated
            case shared.PropertyLeaseMappedTypeStr:
                // res.PropertyLease.Mapped.Str is populated
            case shared.PropertyLeaseMappedTypeNumber:
                // res.PropertyLease.Mapped.Number is populated
            case shared.PropertyLeaseMappedTypeBoolean:
                // res.PropertyLease.Mapped.Boolean is populated
            case shared.PropertyLeaseMappedTypeArrayOfPropertyLease5:
                // res.PropertyLease.Mapped.ArrayOfPropertyLease5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.PatchPropertyLeaseRequest](../../pkg/models/operations/patchpropertyleaserequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.PatchPropertyLeaseResponse](../../pkg/models/operations/patchpropertyleaseresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchPropertyListing

Updates the PropertyListing identified by `id`. Provide the unified PropertyListing fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchPropertyListing" method="patch" path="/property/{connection_id}/listing/{id}" example="property_listing" -->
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

    res, err := s.Property.PatchPropertyListing(ctx, operations.PatchPropertyListingRequest{
        PropertyListing: shared.PropertyListing{
            Address: &shared.PropertyPropertyListingAddress{
                Address1: unifiedgosdk.Pointer("7424 1st Avenue"),
                City: unifiedgosdk.Pointer("Porterville"),
                Country: unifiedgosdk.Pointer("United States"),
                CountryCode: unifiedgosdk.Pointer("US"),
                PostalCode: unifiedgosdk.Pointer("95594-3059"),
                Region: unifiedgosdk.Pointer("Louisiana"),
                RegionCode: unifiedgosdk.Pointer("ID"),
            },
            Amenities: []string{
                "Wifi",
                "Kitchen",
                "Free parking",
            },
            Bathrooms: unifiedgosdk.Pointer[float64](1.0),
            Bedrooms: unifiedgosdk.Pointer[float64](4.0),
            Beds: unifiedgosdk.Pointer[float64](8.0),
            Channels: []shared.PropertyChannel{
                shared.PropertyChannel{
                    Name: unifiedgosdk.Pointer("Booking.com"),
                    WebURL: unifiedgosdk.Pointer("https://gentle-flat.name"),
                },
            },
            CheckInEndTime: unifiedgosdk.Pointer("22:00"),
            CheckInStartTime: unifiedgosdk.Pointer("15:00"),
            CheckOutTime: unifiedgosdk.Pointer("11:00"),
            CleaningFeeAmount: unifiedgosdk.Pointer[float64](134.0),
            CreatedAt: types.MustNewTimeFromString("2021-01-08T09:27:35.485Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            Description: unifiedgosdk.Pointer("Cruentus demoror censura caveo sponte statim. Cursim angulus arbitro barba summopere subnecto curto vulticulus comparo surgo. Carmen deputo defluo abscido conatus arbustum sequi abbas complectus demum."),
            HouseRules: unifiedgosdk.Pointer("No smoking. No parties or events."),
            ID: unifiedgosdk.Pointer("8e17be2b-f93c-42df-8d9b-6b2623efc30f"),
            ImageUrls: []string{
                "https://picsum.photos/seed/cCdY57x3Vw/2822/2061",
                "https://picsum.photos/seed/nH6zsBCr/1004/2259",
            },
            Latitude: unifiedgosdk.Pointer[float64](-73.4369),
            Longitude: unifiedgosdk.Pointer[float64](97.314),
            MaxNights: unifiedgosdk.Pointer[float64](15.0),
            MaxOccupancy: unifiedgosdk.Pointer[float64](5.0),
            Metadata: []shared.PropertyMetadata{},
            MinNights: unifiedgosdk.Pointer[float64](1.0),
            Name: unifiedgosdk.Pointer("ironclad Loft"),
            Rating: unifiedgosdk.Pointer[float64](4.9),
            ReviewCount: unifiedgosdk.Pointer[float64](343.0),
            StartPriceAmount: unifiedgosdk.Pointer[float64](470.0),
            Timezone: unifiedgosdk.Pointer("America/Los_Angeles"),
            Type: shared.PropertyListingTypeRoom.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-11-01T07:40:44.813Z"),
            WebURL: unifiedgosdk.Pointer("https://oval-junior.info"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyListing != nil {
        switch res.PropertyListing.Mapped.Type {
            case shared.PropertyListingMappedTypeMapOfAny:
                // res.PropertyListing.Mapped.MapOfAny is populated
            case shared.PropertyListingMappedTypeStr:
                // res.PropertyListing.Mapped.Str is populated
            case shared.PropertyListingMappedTypeNumber:
                // res.PropertyListing.Mapped.Number is populated
            case shared.PropertyListingMappedTypeBoolean:
                // res.PropertyListing.Mapped.Boolean is populated
            case shared.PropertyListingMappedTypeArrayOfPropertyListing5:
                // res.PropertyListing.Mapped.ArrayOfPropertyListing5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.PatchPropertyListingRequest](../../pkg/models/operations/patchpropertylistingrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.PatchPropertyListingResponse](../../pkg/models/operations/patchpropertylistingresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchPropertyPayment

Updates the PropertyPayment identified by `id`. Provide the unified PropertyPayment fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchPropertyPayment" method="patch" path="/property/{connection_id}/payment/{id}" example="property_payment" -->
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

    res, err := s.Property.PatchPropertyPayment(ctx, operations.PatchPropertyPaymentRequest{
        PropertyPayment: shared.PropertyPayment{
            CreatedAt: types.MustNewTimeFromString("2021-04-12T17:20:54.352Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            ID: unifiedgosdk.Pointer("8742f974-4cc1-499d-b114-68cb9003d408"),
            Metadata: []shared.PropertyMetadata{},
            Method: shared.MethodDebitCard.ToPointer(),
            Notes: unifiedgosdk.Pointer("Velum sequi sumptus acquiro totus cruciamentum conscendo dolor cruciamentum."),
            PaidAt: types.MustNewTimeFromString("2023-12-18T07:11:07.579Z"),
            Status: shared.PropertyPaymentStatusOther.ToPointer(),
            TotalAmount: unifiedgosdk.Pointer[float64](4484.0),
            UpdatedAt: types.MustNewTimeFromString("2021-12-24T10:47:57.010Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyPayment != nil {
        switch res.PropertyPayment.Mapped.Type {
            case shared.PropertyPaymentMappedTypeMapOfAny:
                // res.PropertyPayment.Mapped.MapOfAny is populated
            case shared.PropertyPaymentMappedTypeStr:
                // res.PropertyPayment.Mapped.Str is populated
            case shared.PropertyPaymentMappedTypeNumber:
                // res.PropertyPayment.Mapped.Number is populated
            case shared.PropertyPaymentMappedTypeBoolean:
                // res.PropertyPayment.Mapped.Boolean is populated
            case shared.PropertyPaymentMappedTypeArrayOfPropertyPayment5:
                // res.PropertyPayment.Mapped.ArrayOfPropertyPayment5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.PatchPropertyPaymentRequest](../../pkg/models/operations/patchpropertypaymentrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.PatchPropertyPaymentResponse](../../pkg/models/operations/patchpropertypaymentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchPropertyProspect

Updates the PropertyProspect identified by `id`. Provide the unified PropertyProspect fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchPropertyProspect" method="patch" path="/property/{connection_id}/prospect/{id}" example="property_prospect" -->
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

    res, err := s.Property.PatchPropertyProspect(ctx, operations.PatchPropertyProspectRequest{
        PropertyProspect: shared.PropertyProspect{
            CreatedAt: types.MustNewTimeFromString("2020-10-31T22:28:29.008Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            DesiredMoveInAt: types.MustNewTimeFromString("2024-01-28T11:44:15.995Z"),
            Emails: []shared.PropertyEmail{
                shared.PropertyEmail{
                    Email: "kristian.howe@outlook.com",
                    Type: shared.PropertyEmailTypeHome.ToPointer(),
                },
            },
            FirstName: unifiedgosdk.Pointer("Kristian"),
            ID: unifiedgosdk.Pointer("c1fd5abf-443e-4af7-9ddd-bc3980136704"),
            LastName: unifiedgosdk.Pointer("Howe"),
            MaxRentAmount: unifiedgosdk.Pointer[float64](1113.0),
            Metadata: []shared.PropertyMetadata{},
            Name: unifiedgosdk.Pointer("Kristian Howe"),
            Source: unifiedgosdk.Pointer("Walk-in"),
            Status: shared.PropertyProspectStatusLeased.ToPointer(),
            Telephones: []shared.PropertyTelephone{
                shared.PropertyTelephone{
                    Telephone: "+12616412510",
                    Type: shared.PropertyTelephoneTypeMobile.ToPointer(),
                },
            },
            UpdatedAt: types.MustNewTimeFromString("2026-11-20T14:04:56.346Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyProspect != nil {
        switch res.PropertyProspect.Mapped.Type {
            case shared.PropertyProspectMappedTypeMapOfAny:
                // res.PropertyProspect.Mapped.MapOfAny is populated
            case shared.PropertyProspectMappedTypeStr:
                // res.PropertyProspect.Mapped.Str is populated
            case shared.PropertyProspectMappedTypeNumber:
                // res.PropertyProspect.Mapped.Number is populated
            case shared.PropertyProspectMappedTypeBoolean:
                // res.PropertyProspect.Mapped.Boolean is populated
            case shared.PropertyProspectMappedTypeArrayOfPropertyProspect5:
                // res.PropertyProspect.Mapped.ArrayOfPropertyProspect5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.PatchPropertyProspectRequest](../../pkg/models/operations/patchpropertyprospectrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.PatchPropertyProspectResponse](../../pkg/models/operations/patchpropertyprospectresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchPropertyReservation

Updates the PropertyReservation identified by `id`. Provide the unified PropertyReservation fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchPropertyReservation" method="patch" path="/property/{connection_id}/reservation/{id}" example="property_reservation" -->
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

    res, err := s.Property.PatchPropertyReservation(ctx, operations.PatchPropertyReservationRequest{
        PropertyReservation: shared.PropertyReservation{
            Adults: unifiedgosdk.Pointer[float64](4.0),
            BalanceAmount: unifiedgosdk.Pointer[float64](2181.6),
            Children: unifiedgosdk.Pointer[float64](2.0),
            ConfirmationCode: unifiedgosdk.Pointer("TDDQ88ZYCY"),
            CreatedAt: types.MustNewTimeFromString("2022-06-03T01:40:03.655Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            EndAt: types.MustNewTimeFromString("2022-10-06T17:17:08.838Z"),
            EstimatedDepartureTime: unifiedgosdk.Pointer("10:00"),
            GuestEmail: unifiedgosdk.Pointer("mariam.metz@hotmail.com"),
            GuestName: unifiedgosdk.Pointer("Mariam Metz"),
            Guests: unifiedgosdk.Pointer[float64](6.0),
            ID: unifiedgosdk.Pointer("a636f5e8-e7b7-4a11-b77c-d19458673647"),
            LineItems: []shared.PropertyLineitem{
                shared.PropertyLineitem{
                    Amount: unifiedgosdk.Pointer[float64](1980.0),
                    Description: unifiedgosdk.Pointer("11 nights"),
                    IsMandatory: unifiedgosdk.Pointer(true),
                    Name: unifiedgosdk.Pointer("Accommodation"),
                    Type: shared.PropertyLineitemTypeBase.ToPointer(),
                },
                shared.PropertyLineitem{
                    Amount: unifiedgosdk.Pointer[float64](162.0),
                    IsMandatory: unifiedgosdk.Pointer(true),
                    Name: unifiedgosdk.Pointer("Cleaning fee"),
                    Type: shared.PropertyLineitemTypeFee.ToPointer(),
                },
                shared.PropertyLineitem{
                    Amount: unifiedgosdk.Pointer[float64](237.6),
                    IsMandatory: unifiedgosdk.Pointer(true),
                    Name: unifiedgosdk.Pointer("Lodging tax"),
                    Type: shared.PropertyLineitemTypeTax.ToPointer(),
                },
                shared.PropertyLineitem{
                    Amount: unifiedgosdk.Pointer[float64](-198.0),
                    IsMandatory: unifiedgosdk.Pointer(false),
                    Name: unifiedgosdk.Pointer("Weekly discount"),
                    Type: shared.PropertyLineitemTypeDiscount.ToPointer(),
                },
            },
            Metadata: []shared.PropertyMetadata{},
            Nights: unifiedgosdk.Pointer[float64](11.0),
            Notes: unifiedgosdk.Pointer("Volva quas trepide vae earum temptatio tertius dedico adfectus veniam."),
            PaidAmount: unifiedgosdk.Pointer[float64](0.0),
            Pets: unifiedgosdk.Pointer[float64](1.0),
            Source: unifiedgosdk.Pointer("Vrbo"),
            StartAt: types.MustNewTimeFromString("2022-09-25T17:17:08.838Z"),
            Status: shared.PropertyReservationStatusPending.ToPointer(),
            TotalAmount: unifiedgosdk.Pointer[float64](2181.6),
            UpdatedAt: types.MustNewTimeFromString("2022-11-22T07:48:27.612Z"),
            WebURL: unifiedgosdk.Pointer("https://winged-lox.name/"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyReservation != nil {
        switch res.PropertyReservation.Mapped.Type {
            case shared.PropertyReservationMappedTypeMapOfAny:
                // res.PropertyReservation.Mapped.MapOfAny is populated
            case shared.PropertyReservationMappedTypeStr:
                // res.PropertyReservation.Mapped.Str is populated
            case shared.PropertyReservationMappedTypeNumber:
                // res.PropertyReservation.Mapped.Number is populated
            case shared.PropertyReservationMappedTypeBoolean:
                // res.PropertyReservation.Mapped.Boolean is populated
            case shared.PropertyReservationMappedTypeArrayOfPropertyReservation5:
                // res.PropertyReservation.Mapped.ArrayOfPropertyReservation5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                    | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                                        | :heavy_check_mark:                                                                                           | The context to use for the request.                                                                          |
| `request`                                                                                                    | [operations.PatchPropertyReservationRequest](../../pkg/models/operations/patchpropertyreservationrequest.md) | :heavy_check_mark:                                                                                           | The request object to use for the request.                                                                   |
| `opts`                                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                                 | :heavy_minus_sign:                                                                                           | The options for this request.                                                                                |

### Response

**[*operations.PatchPropertyReservationResponse](../../pkg/models/operations/patchpropertyreservationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchPropertyResident

Updates the PropertyResident identified by `id`. Provide the unified PropertyResident fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchPropertyResident" method="patch" path="/property/{connection_id}/resident/{id}" example="property_resident" -->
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

    res, err := s.Property.PatchPropertyResident(ctx, operations.PatchPropertyResidentRequest{
        PropertyResident: shared.PropertyResident{
            BalanceAmount: unifiedgosdk.Pointer[float64](1150.0),
            CreatedAt: types.MustNewTimeFromString("2020-07-09T03:49:17.269Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            Emails: []shared.PropertyEmail{
                shared.PropertyEmail{
                    Email: "sallie.daniel@hotmail.com",
                    Type: shared.PropertyEmailTypeHome.ToPointer(),
                },
            },
            FirstName: unifiedgosdk.Pointer("Sallie"),
            ID: unifiedgosdk.Pointer("0a71995c-a1fb-495e-846a-d45383e06d35"),
            LastName: unifiedgosdk.Pointer("Daniel"),
            Metadata: []shared.PropertyMetadata{},
            MoveInAt: types.MustNewTimeFromString("2022-12-15T17:17:10.101Z"),
            Name: unifiedgosdk.Pointer("Sallie Daniel"),
            Notes: unifiedgosdk.Pointer("Ait canto arguo optio ventus adiuvo odio abeo."),
            Status: shared.PropertyResidentStatusOther.ToPointer(),
            Telephones: []shared.PropertyTelephone{
                shared.PropertyTelephone{
                    Telephone: "+13365370073",
                    Type: shared.PropertyTelephoneTypeMobile.ToPointer(),
                },
            },
            Type: shared.PropertyResidentTypeCoResident.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2022-01-02T08:07:55.235Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyResident != nil {
        switch res.PropertyResident.Mapped.Type {
            case shared.PropertyResidentMappedTypeMapOfAny:
                // res.PropertyResident.Mapped.MapOfAny is populated
            case shared.PropertyResidentMappedTypeStr:
                // res.PropertyResident.Mapped.Str is populated
            case shared.PropertyResidentMappedTypeNumber:
                // res.PropertyResident.Mapped.Number is populated
            case shared.PropertyResidentMappedTypeBoolean:
                // res.PropertyResident.Mapped.Boolean is populated
            case shared.PropertyResidentMappedTypeArrayOfPropertyResident5:
                // res.PropertyResident.Mapped.ArrayOfPropertyResident5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.PatchPropertyResidentRequest](../../pkg/models/operations/patchpropertyresidentrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.PatchPropertyResidentResponse](../../pkg/models/operations/patchpropertyresidentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchPropertyReview

Updates the PropertyReview identified by `id`. Provide the unified PropertyReview fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchPropertyReview" method="patch" path="/property/{connection_id}/review/{id}" example="property_review" -->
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

    res, err := s.Property.PatchPropertyReview(ctx, operations.PatchPropertyReviewRequest{
        PropertyReview: shared.PropertyReview{
            AuthorName: unifiedgosdk.Pointer("Hilma Volkman"),
            CategoryRatings: []shared.PropertyCategoryrating{
                shared.PropertyCategoryrating{
                    Category: shared.PropertyCategoryratingCategoryCleanliness.ToPointer(),
                    Comment: unifiedgosdk.Pointer("Sum blanditiis terreo adinventitias capitulus dolorem verus studio voluptates temperantia."),
                    Rating: unifiedgosdk.Pointer[float64](5.0),
                },
                shared.PropertyCategoryrating{
                    Category: shared.PropertyCategoryratingCategoryAccuracy.ToPointer(),
                    Comment: unifiedgosdk.Pointer("Avarus caelum curvo utor odit arcesso quisquam."),
                    Rating: unifiedgosdk.Pointer[float64](4.0),
                },
                shared.PropertyCategoryrating{
                    Category: shared.PropertyCategoryratingCategoryCommunication.ToPointer(),
                    Rating: unifiedgosdk.Pointer[float64](1.0),
                },
                shared.PropertyCategoryrating{
                    Category: shared.PropertyCategoryratingCategoryCheckin.ToPointer(),
                    Rating: unifiedgosdk.Pointer[float64](1.0),
                },
                shared.PropertyCategoryrating{
                    Category: shared.PropertyCategoryratingCategoryLocation.ToPointer(),
                    Rating: unifiedgosdk.Pointer[float64](2.0),
                },
                shared.PropertyCategoryrating{
                    Category: shared.PropertyCategoryratingCategoryValue.ToPointer(),
                    Comment: unifiedgosdk.Pointer("Iusto artificiose odit nemo sui."),
                    Rating: unifiedgosdk.Pointer[float64](5.0),
                },
            },
            Content: unifiedgosdk.Pointer("Attonbitus comitatus auditor. Tergo nostrum deleo vomica comprehendo tertius summopere. Apparatus incidunt tabula pauci confido colo fugiat umquam perferendis amitto."),
            CreatedAt: types.MustNewTimeFromString("2022-10-17T11:17:07.682Z"),
            ID: unifiedgosdk.Pointer("c39c3201-5fdc-4d29-bfef-f5929d7ab9d8"),
            IsPublic: unifiedgosdk.Pointer(true),
            Metadata: []shared.PropertyMetadata{},
            PrivateFeedback: unifiedgosdk.Pointer("Patria stella magni."),
            Rating: unifiedgosdk.Pointer[float64](3.0),
            Source: unifiedgosdk.Pointer("Airbnb"),
            UpdatedAt: types.MustNewTimeFromString("2026-04-06T11:14:15.104Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyReview != nil {
        switch res.PropertyReview.Mapped.Type {
            case shared.PropertyReviewMappedTypeMapOfAny:
                // res.PropertyReview.Mapped.MapOfAny is populated
            case shared.PropertyReviewMappedTypeStr:
                // res.PropertyReview.Mapped.Str is populated
            case shared.PropertyReviewMappedTypeNumber:
                // res.PropertyReview.Mapped.Number is populated
            case shared.PropertyReviewMappedTypeBoolean:
                // res.PropertyReview.Mapped.Boolean is populated
            case shared.PropertyReviewMappedTypeArrayOfPropertyReview5:
                // res.PropertyReview.Mapped.ArrayOfPropertyReview5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.PatchPropertyReviewRequest](../../pkg/models/operations/patchpropertyreviewrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.PatchPropertyReviewResponse](../../pkg/models/operations/patchpropertyreviewresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchPropertyUnit

Updates the PropertyUnit identified by `id`. Provide the unified PropertyUnit fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchPropertyUnit" method="patch" path="/property/{connection_id}/unit/{id}" example="property_unit" -->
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

    res, err := s.Property.PatchPropertyUnit(ctx, operations.PatchPropertyUnitRequest{
        PropertyUnit: shared.PropertyUnit{
            Amenities: []string{
                "Dishwasher",
                "In-unit laundry",
                "Balcony",
            },
            Bathrooms: unifiedgosdk.Pointer[float64](3.0),
            Bedrooms: unifiedgosdk.Pointer[float64](2.0),
            CreatedAt: types.MustNewTimeFromString("2022-05-30T23:01:41.452Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            Description: unifiedgosdk.Pointer("Conqueror optio vix fuga voveo."),
            Floor: unifiedgosdk.Pointer("2"),
            ID: unifiedgosdk.Pointer("7cd27031-0132-4b03-9cbf-58fd7d4b8cf0"),
            ImageUrls: []string{},
            IsAvailable: unifiedgosdk.Pointer(false),
            MarketRentAmount: unifiedgosdk.Pointer[float64](3829.0),
            Metadata: []shared.PropertyMetadata{},
            Name: unifiedgosdk.Pointer("1946"),
            SquareFeet: unifiedgosdk.Pointer[float64](598.0),
            Status: shared.PropertyUnitStatusUnavailable.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-04-29T11:39:27.225Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyUnit != nil {
        switch res.PropertyUnit.Mapped.Type {
            case shared.PropertyUnitMappedTypeMapOfAny:
                // res.PropertyUnit.Mapped.MapOfAny is populated
            case shared.PropertyUnitMappedTypeStr:
                // res.PropertyUnit.Mapped.Str is populated
            case shared.PropertyUnitMappedTypeNumber:
                // res.PropertyUnit.Mapped.Number is populated
            case shared.PropertyUnitMappedTypeBoolean:
                // res.PropertyUnit.Mapped.Boolean is populated
            case shared.PropertyUnitMappedTypeArrayOfPropertyUnit5:
                // res.PropertyUnit.Mapped.ArrayOfPropertyUnit5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.PatchPropertyUnitRequest](../../pkg/models/operations/patchpropertyunitrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.PatchPropertyUnitResponse](../../pkg/models/operations/patchpropertyunitresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchPropertyWorkorder

Updates the PropertyWorkorder identified by `id`. Provide the unified PropertyWorkorder fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchPropertyWorkorder" method="patch" path="/property/{connection_id}/workorder/{id}" example="property_workorder" -->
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

    res, err := s.Property.PatchPropertyWorkorder(ctx, operations.PatchPropertyWorkorderRequest{
        PropertyWorkorder: shared.PropertyWorkorder{
            Category: unifiedgosdk.Pointer("General"),
            CompletedAt: types.MustNewTimeFromString("2021-12-17T02:01:33.369Z"),
            CostAmount: unifiedgosdk.Pointer[float64](1363.0),
            CreatedAt: types.MustNewTimeFromString("2020-02-29T13:01:14.602Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            Description: unifiedgosdk.Pointer("Substantia confido accommodo verumtamen valetudo numquam."),
            DueAt: types.MustNewTimeFromString("2024-01-05T21:50:39.334Z"),
            ID: unifiedgosdk.Pointer("10bdc378-b215-44b7-917d-dffc5abf82ad"),
            IsEntryPermitted: unifiedgosdk.Pointer(false),
            Metadata: []shared.PropertyMetadata{},
            Name: unifiedgosdk.Pointer("Broken dishwasher"),
            Priority: shared.PriorityHigh.ToPointer(),
            ScheduledAt: types.MustNewTimeFromString("2024-01-02T03:43:37.840Z"),
            Status: shared.PropertyWorkorderStatusCompleted.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2020-11-29T15:37:04.378Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyWorkorder != nil {
        switch res.PropertyWorkorder.Mapped.Type {
            case shared.PropertyWorkorderMappedTypeMapOfAny:
                // res.PropertyWorkorder.Mapped.MapOfAny is populated
            case shared.PropertyWorkorderMappedTypeStr:
                // res.PropertyWorkorder.Mapped.Str is populated
            case shared.PropertyWorkorderMappedTypeNumber:
                // res.PropertyWorkorder.Mapped.Number is populated
            case shared.PropertyWorkorderMappedTypeBoolean:
                // res.PropertyWorkorder.Mapped.Boolean is populated
            case shared.PropertyWorkorderMappedTypeArrayOfPropertyWorkorder5:
                // res.PropertyWorkorder.Mapped.ArrayOfPropertyWorkorder5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.PatchPropertyWorkorderRequest](../../pkg/models/operations/patchpropertyworkorderrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.PatchPropertyWorkorderResponse](../../pkg/models/operations/patchpropertyworkorderresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveAnalyticsProperty

Deletes the AnalyticsProperty identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeAnalyticsProperty" method="delete" path="/analytics/{connection_id}/property/{id}" -->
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

    res, err := s.Property.RemoveAnalyticsProperty(ctx, operations.RemoveAnalyticsPropertyRequest{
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
| `request`                                                                                                  | [operations.RemoveAnalyticsPropertyRequest](../../pkg/models/operations/removeanalyticspropertyrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.RemoveAnalyticsPropertyResponse](../../pkg/models/operations/removeanalyticspropertyresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemovePropertyBuilding

Deletes the PropertyBuilding identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removePropertyBuilding" method="delete" path="/property/{connection_id}/building/{id}" -->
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

    res, err := s.Property.RemovePropertyBuilding(ctx, operations.RemovePropertyBuildingRequest{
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
| `request`                                                                                                | [operations.RemovePropertyBuildingRequest](../../pkg/models/operations/removepropertybuildingrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.RemovePropertyBuildingResponse](../../pkg/models/operations/removepropertybuildingresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemovePropertyCharge

Deletes the PropertyCharge identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removePropertyCharge" method="delete" path="/property/{connection_id}/charge/{id}" -->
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

    res, err := s.Property.RemovePropertyCharge(ctx, operations.RemovePropertyChargeRequest{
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
| `request`                                                                                            | [operations.RemovePropertyChargeRequest](../../pkg/models/operations/removepropertychargerequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.RemovePropertyChargeResponse](../../pkg/models/operations/removepropertychargeresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemovePropertyGuest

Deletes the PropertyGuest identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removePropertyGuest" method="delete" path="/property/{connection_id}/guest/{id}" -->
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

    res, err := s.Property.RemovePropertyGuest(ctx, operations.RemovePropertyGuestRequest{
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
| `request`                                                                                          | [operations.RemovePropertyGuestRequest](../../pkg/models/operations/removepropertyguestrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.RemovePropertyGuestResponse](../../pkg/models/operations/removepropertyguestresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemovePropertyLease

Deletes the PropertyLease identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removePropertyLease" method="delete" path="/property/{connection_id}/lease/{id}" -->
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

    res, err := s.Property.RemovePropertyLease(ctx, operations.RemovePropertyLeaseRequest{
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
| `request`                                                                                          | [operations.RemovePropertyLeaseRequest](../../pkg/models/operations/removepropertyleaserequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.RemovePropertyLeaseResponse](../../pkg/models/operations/removepropertyleaseresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemovePropertyListing

Deletes the PropertyListing identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removePropertyListing" method="delete" path="/property/{connection_id}/listing/{id}" -->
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

    res, err := s.Property.RemovePropertyListing(ctx, operations.RemovePropertyListingRequest{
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
| `request`                                                                                              | [operations.RemovePropertyListingRequest](../../pkg/models/operations/removepropertylistingrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.RemovePropertyListingResponse](../../pkg/models/operations/removepropertylistingresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemovePropertyPayment

Deletes the PropertyPayment identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removePropertyPayment" method="delete" path="/property/{connection_id}/payment/{id}" -->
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

    res, err := s.Property.RemovePropertyPayment(ctx, operations.RemovePropertyPaymentRequest{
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
| `request`                                                                                              | [operations.RemovePropertyPaymentRequest](../../pkg/models/operations/removepropertypaymentrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.RemovePropertyPaymentResponse](../../pkg/models/operations/removepropertypaymentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemovePropertyProspect

Deletes the PropertyProspect identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removePropertyProspect" method="delete" path="/property/{connection_id}/prospect/{id}" -->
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

    res, err := s.Property.RemovePropertyProspect(ctx, operations.RemovePropertyProspectRequest{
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
| `request`                                                                                                | [operations.RemovePropertyProspectRequest](../../pkg/models/operations/removepropertyprospectrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.RemovePropertyProspectResponse](../../pkg/models/operations/removepropertyprospectresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemovePropertyReservation

Deletes the PropertyReservation identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removePropertyReservation" method="delete" path="/property/{connection_id}/reservation/{id}" -->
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

    res, err := s.Property.RemovePropertyReservation(ctx, operations.RemovePropertyReservationRequest{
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

| Parameter                                                                                                      | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                                          | :heavy_check_mark:                                                                                             | The context to use for the request.                                                                            |
| `request`                                                                                                      | [operations.RemovePropertyReservationRequest](../../pkg/models/operations/removepropertyreservationrequest.md) | :heavy_check_mark:                                                                                             | The request object to use for the request.                                                                     |
| `opts`                                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                                   | :heavy_minus_sign:                                                                                             | The options for this request.                                                                                  |

### Response

**[*operations.RemovePropertyReservationResponse](../../pkg/models/operations/removepropertyreservationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemovePropertyResident

Deletes the PropertyResident identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removePropertyResident" method="delete" path="/property/{connection_id}/resident/{id}" -->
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

    res, err := s.Property.RemovePropertyResident(ctx, operations.RemovePropertyResidentRequest{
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
| `request`                                                                                                | [operations.RemovePropertyResidentRequest](../../pkg/models/operations/removepropertyresidentrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.RemovePropertyResidentResponse](../../pkg/models/operations/removepropertyresidentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemovePropertyUnit

Deletes the PropertyUnit identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removePropertyUnit" method="delete" path="/property/{connection_id}/unit/{id}" -->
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

    res, err := s.Property.RemovePropertyUnit(ctx, operations.RemovePropertyUnitRequest{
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

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.RemovePropertyUnitRequest](../../pkg/models/operations/removepropertyunitrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.RemovePropertyUnitResponse](../../pkg/models/operations/removepropertyunitresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemovePropertyWorkorder

Deletes the PropertyWorkorder identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removePropertyWorkorder" method="delete" path="/property/{connection_id}/workorder/{id}" -->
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

    res, err := s.Property.RemovePropertyWorkorder(ctx, operations.RemovePropertyWorkorderRequest{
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
| `request`                                                                                                  | [operations.RemovePropertyWorkorderRequest](../../pkg/models/operations/removepropertyworkorderrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.RemovePropertyWorkorderResponse](../../pkg/models/operations/removepropertyworkorderresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateAnalyticsProperty

Updates the AnalyticsProperty identified by `id`. Provide the unified AnalyticsProperty fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateAnalyticsProperty" method="put" path="/analytics/{connection_id}/property/{id}" example="analytics_property" -->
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

    res, err := s.Property.UpdateAnalyticsProperty(ctx, operations.UpdateAnalyticsPropertyRequest{
        AnalyticsProperty: shared.AnalyticsProperty{
            CreatedAt: types.MustNewTimeFromString("2021-09-05T19:04:58.430Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            ID: unifiedgosdk.Pointer("a08038a5-f85d-43ed-95fa-7e09ffb99bf8"),
            Name: unifiedgosdk.Pointer("Graham - Glover"),
            Timezone: unifiedgosdk.Pointer("UTC"),
            UpdatedAt: types.MustNewTimeFromString("2021-09-15T04:05:27.512Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AnalyticsProperty != nil {
        switch res.AnalyticsProperty.Mapped.Type {
            case shared.AnalyticsPropertyMappedTypeMapOfAny:
                // res.AnalyticsProperty.Mapped.MapOfAny is populated
            case shared.AnalyticsPropertyMappedTypeStr:
                // res.AnalyticsProperty.Mapped.Str is populated
            case shared.AnalyticsPropertyMappedTypeNumber:
                // res.AnalyticsProperty.Mapped.Number is populated
            case shared.AnalyticsPropertyMappedTypeBoolean:
                // res.AnalyticsProperty.Mapped.Boolean is populated
            case shared.AnalyticsPropertyMappedTypeArrayOfAnalyticsProperty5:
                // res.AnalyticsProperty.Mapped.ArrayOfAnalyticsProperty5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                      | :heavy_check_mark:                                                                                         | The context to use for the request.                                                                        |
| `request`                                                                                                  | [operations.UpdateAnalyticsPropertyRequest](../../pkg/models/operations/updateanalyticspropertyrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.UpdateAnalyticsPropertyResponse](../../pkg/models/operations/updateanalyticspropertyresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdatePropertyBuilding

Updates the PropertyBuilding identified by `id`. Provide the unified PropertyBuilding fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updatePropertyBuilding" method="put" path="/property/{connection_id}/building/{id}" example="property_building" -->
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

    res, err := s.Property.UpdatePropertyBuilding(ctx, operations.UpdatePropertyBuildingRequest{
        PropertyBuilding: shared.PropertyBuilding{
            Address: &shared.PropertyPropertyBuildingAddress{
                Address1: unifiedgosdk.Pointer("29067 West Street"),
                City: unifiedgosdk.Pointer("West Noemy"),
                Country: unifiedgosdk.Pointer("United States"),
                CountryCode: unifiedgosdk.Pointer("US"),
                PostalCode: unifiedgosdk.Pointer("72912-3359"),
                Region: unifiedgosdk.Pointer("Arkansas"),
                RegionCode: unifiedgosdk.Pointer("NJ"),
            },
            CreatedAt: types.MustNewTimeFromString("2023-05-07T18:53:59.761Z"),
            Description: unifiedgosdk.Pointer("Auctus asporto deserunt uredo vae adsidue mollitia laboriosam temeritas cerno. Venustas maiores consectetur. Cito somnus provident."),
            Emails: []shared.PropertyEmail{
                shared.PropertyEmail{
                    Email: "Nathan_Walter@gmail.com",
                    Type: shared.PropertyEmailTypeWork.ToPointer(),
                },
            },
            ID: unifiedgosdk.Pointer("129b7c3d-7bea-4051-bcab-8b4ea77a0548"),
            ImageUrls: []string{
                "https://picsum.photos/seed/iKwTH/3933/54",
            },
            IsActive: unifiedgosdk.Pointer(false),
            Latitude: unifiedgosdk.Pointer[float64](-57.9167),
            Longitude: unifiedgosdk.Pointer[float64](167.1389),
            Metadata: []shared.PropertyMetadata{},
            Name: unifiedgosdk.Pointer("Murphy Ways Lofts"),
            Telephones: []shared.PropertyTelephone{
                shared.PropertyTelephone{
                    Telephone: "+19309710348",
                    Type: shared.PropertyTelephoneTypeWork.ToPointer(),
                },
            },
            Timezone: unifiedgosdk.Pointer("America/Los_Angeles"),
            Type: shared.PropertyBuildingTypeStudent.ToPointer(),
            UnitCount: unifiedgosdk.Pointer[float64](132.0),
            UpdatedAt: types.MustNewTimeFromString("2026-10-10T09:20:13.103Z"),
            YearBuilt: unifiedgosdk.Pointer[float64](1963.0),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyBuilding != nil {
        switch res.PropertyBuilding.Mapped.Type {
            case shared.PropertyBuildingMappedTypeMapOfAny:
                // res.PropertyBuilding.Mapped.MapOfAny is populated
            case shared.PropertyBuildingMappedTypeStr:
                // res.PropertyBuilding.Mapped.Str is populated
            case shared.PropertyBuildingMappedTypeNumber:
                // res.PropertyBuilding.Mapped.Number is populated
            case shared.PropertyBuildingMappedTypeBoolean:
                // res.PropertyBuilding.Mapped.Boolean is populated
            case shared.PropertyBuildingMappedTypeArrayOfPropertyBuilding5:
                // res.PropertyBuilding.Mapped.ArrayOfPropertyBuilding5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.UpdatePropertyBuildingRequest](../../pkg/models/operations/updatepropertybuildingrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.UpdatePropertyBuildingResponse](../../pkg/models/operations/updatepropertybuildingresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdatePropertyCharge

Updates the PropertyCharge identified by `id`. Provide the unified PropertyCharge fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updatePropertyCharge" method="put" path="/property/{connection_id}/charge/{id}" example="property_charge" -->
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

    res, err := s.Property.UpdatePropertyCharge(ctx, operations.UpdatePropertyChargeRequest{
        PropertyCharge: shared.PropertyCharge{
            BalanceAmount: unifiedgosdk.Pointer[float64](2174.0),
            CreatedAt: types.MustNewTimeFromString("2020-02-13T15:06:35.052Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            DueAt: types.MustNewTimeFromString("2023-06-13T08:54:02.758Z"),
            ID: unifiedgosdk.Pointer("9a9722a3-c455-477b-979c-4a418b6448f9"),
            IsRecurring: unifiedgosdk.Pointer(true),
            Metadata: []shared.PropertyMetadata{},
            Name: unifiedgosdk.Pointer("Rent"),
            PostedAt: types.MustNewTimeFromString("2023-06-13T08:54:02.758Z"),
            TotalAmount: unifiedgosdk.Pointer[float64](2174.0),
            Type: shared.PropertyChargeTypeRent.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2021-08-09T13:34:54.586Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyCharge != nil {
        switch res.PropertyCharge.Mapped.Type {
            case shared.PropertyChargeMappedTypeMapOfAny:
                // res.PropertyCharge.Mapped.MapOfAny is populated
            case shared.PropertyChargeMappedTypeStr:
                // res.PropertyCharge.Mapped.Str is populated
            case shared.PropertyChargeMappedTypeNumber:
                // res.PropertyCharge.Mapped.Number is populated
            case shared.PropertyChargeMappedTypeBoolean:
                // res.PropertyCharge.Mapped.Boolean is populated
            case shared.PropertyChargeMappedTypeArrayOfPropertyCharge5:
                // res.PropertyCharge.Mapped.ArrayOfPropertyCharge5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.UpdatePropertyChargeRequest](../../pkg/models/operations/updatepropertychargerequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.UpdatePropertyChargeResponse](../../pkg/models/operations/updatepropertychargeresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdatePropertyGuest

Updates the PropertyGuest identified by `id`. Provide the unified PropertyGuest fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updatePropertyGuest" method="put" path="/property/{connection_id}/guest/{id}" example="property_guest" -->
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

    res, err := s.Property.UpdatePropertyGuest(ctx, operations.UpdatePropertyGuestRequest{
        PropertyGuest: shared.PropertyGuest{
            Address: &shared.PropertyPropertyGuestAddress{
                Address1: unifiedgosdk.Pointer("5781 Jules Rest"),
                City: unifiedgosdk.Pointer("Brandiborough"),
                Country: unifiedgosdk.Pointer("Uruguay"),
                CountryCode: unifiedgosdk.Pointer("IS"),
                PostalCode: unifiedgosdk.Pointer("29167"),
                Region: unifiedgosdk.Pointer("Mississippi"),
            },
            CompanyName: unifiedgosdk.Pointer("Hettinger - Lockman"),
            CreatedAt: types.MustNewTimeFromString("2021-10-17T05:59:05.070Z"),
            Emails: []shared.PropertyEmail{
                shared.PropertyEmail{
                    Email: "ed.pacocha@icloud.com",
                    Type: shared.PropertyEmailTypeHome.ToPointer(),
                },
            },
            FirstName: unifiedgosdk.Pointer("Ed"),
            ID: unifiedgosdk.Pointer("db1dc1db-35cb-42cd-b9ac-a2ba534e648b"),
            ImageURL: unifiedgosdk.Pointer("https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/48.jpg"),
            Language: unifiedgosdk.Pointer("es"),
            LastName: unifiedgosdk.Pointer("Pacocha"),
            Metadata: []shared.PropertyMetadata{},
            Name: unifiedgosdk.Pointer("Ed Pacocha"),
            Nationality: unifiedgosdk.Pointer("AW"),
            Notes: unifiedgosdk.Pointer("Officia cinis corrumpo conspergo delibero contra bos repellat."),
            Telephones: []shared.PropertyTelephone{
                shared.PropertyTelephone{
                    Telephone: "+14843285877",
                    Type: shared.PropertyTelephoneTypeMobile.ToPointer(),
                },
            },
            UpdatedAt: types.MustNewTimeFromString("2025-08-14T11:19:48.806Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyGuest != nil {
        switch res.PropertyGuest.Mapped.Type {
            case shared.PropertyGuestMappedTypeMapOfAny:
                // res.PropertyGuest.Mapped.MapOfAny is populated
            case shared.PropertyGuestMappedTypeStr:
                // res.PropertyGuest.Mapped.Str is populated
            case shared.PropertyGuestMappedTypeNumber:
                // res.PropertyGuest.Mapped.Number is populated
            case shared.PropertyGuestMappedTypeBoolean:
                // res.PropertyGuest.Mapped.Boolean is populated
            case shared.PropertyGuestMappedTypeArrayOfPropertyGuest5:
                // res.PropertyGuest.Mapped.ArrayOfPropertyGuest5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.UpdatePropertyGuestRequest](../../pkg/models/operations/updatepropertyguestrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.UpdatePropertyGuestResponse](../../pkg/models/operations/updatepropertyguestresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdatePropertyLease

Updates the PropertyLease identified by `id`. Provide the unified PropertyLease fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updatePropertyLease" method="put" path="/property/{connection_id}/lease/{id}" example="property_lease" -->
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

    res, err := s.Property.UpdatePropertyLease(ctx, operations.UpdatePropertyLeaseRequest{
        PropertyLease: shared.PropertyLease{
            BalanceAmount: unifiedgosdk.Pointer[float64](0.0),
            CreatedAt: types.MustNewTimeFromString("2023-06-18T17:26:45.443Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            EndAt: types.MustNewTimeFromString("2023-10-11T17:49:50.467Z"),
            ID: unifiedgosdk.Pointer("0e77e12f-5a4d-4c4d-9c14-fa5e7b3505e0"),
            IsMonthToMonth: unifiedgosdk.Pointer(true),
            Metadata: []shared.PropertyMetadata{},
            MoveInAt: types.MustNewTimeFromString("2022-10-11T17:49:50.467Z"),
            Notes: unifiedgosdk.Pointer("Ascisco aliquam vulariter brevis amissio."),
            RentAmount: unifiedgosdk.Pointer[float64](974.0),
            StartAt: types.MustNewTimeFromString("2022-10-11T17:49:50.467Z"),
            Status: shared.PropertyLeaseStatusActive.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-01-27T20:20:49.910Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyLease != nil {
        switch res.PropertyLease.Mapped.Type {
            case shared.PropertyLeaseMappedTypeMapOfAny:
                // res.PropertyLease.Mapped.MapOfAny is populated
            case shared.PropertyLeaseMappedTypeStr:
                // res.PropertyLease.Mapped.Str is populated
            case shared.PropertyLeaseMappedTypeNumber:
                // res.PropertyLease.Mapped.Number is populated
            case shared.PropertyLeaseMappedTypeBoolean:
                // res.PropertyLease.Mapped.Boolean is populated
            case shared.PropertyLeaseMappedTypeArrayOfPropertyLease5:
                // res.PropertyLease.Mapped.ArrayOfPropertyLease5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.UpdatePropertyLeaseRequest](../../pkg/models/operations/updatepropertyleaserequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.UpdatePropertyLeaseResponse](../../pkg/models/operations/updatepropertyleaseresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdatePropertyListing

Updates the PropertyListing identified by `id`. Provide the unified PropertyListing fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updatePropertyListing" method="put" path="/property/{connection_id}/listing/{id}" example="property_listing" -->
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

    res, err := s.Property.UpdatePropertyListing(ctx, operations.UpdatePropertyListingRequest{
        PropertyListing: shared.PropertyListing{
            Address: &shared.PropertyPropertyListingAddress{
                Address1: unifiedgosdk.Pointer("7424 1st Avenue"),
                City: unifiedgosdk.Pointer("Porterville"),
                Country: unifiedgosdk.Pointer("United States"),
                CountryCode: unifiedgosdk.Pointer("US"),
                PostalCode: unifiedgosdk.Pointer("95594-3059"),
                Region: unifiedgosdk.Pointer("Louisiana"),
                RegionCode: unifiedgosdk.Pointer("ID"),
            },
            Amenities: []string{
                "Wifi",
                "Kitchen",
                "Free parking",
            },
            Bathrooms: unifiedgosdk.Pointer[float64](1.0),
            Bedrooms: unifiedgosdk.Pointer[float64](4.0),
            Beds: unifiedgosdk.Pointer[float64](8.0),
            Channels: []shared.PropertyChannel{
                shared.PropertyChannel{
                    Name: unifiedgosdk.Pointer("Booking.com"),
                    WebURL: unifiedgosdk.Pointer("https://gentle-flat.name"),
                },
            },
            CheckInEndTime: unifiedgosdk.Pointer("22:00"),
            CheckInStartTime: unifiedgosdk.Pointer("15:00"),
            CheckOutTime: unifiedgosdk.Pointer("11:00"),
            CleaningFeeAmount: unifiedgosdk.Pointer[float64](134.0),
            CreatedAt: types.MustNewTimeFromString("2021-01-08T09:27:35.485Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            Description: unifiedgosdk.Pointer("Cruentus demoror censura caveo sponte statim. Cursim angulus arbitro barba summopere subnecto curto vulticulus comparo surgo. Carmen deputo defluo abscido conatus arbustum sequi abbas complectus demum."),
            HouseRules: unifiedgosdk.Pointer("No smoking. No parties or events."),
            ID: unifiedgosdk.Pointer("8e17be2b-f93c-42df-8d9b-6b2623efc30f"),
            ImageUrls: []string{
                "https://picsum.photos/seed/cCdY57x3Vw/2822/2061",
                "https://picsum.photos/seed/nH6zsBCr/1004/2259",
            },
            Latitude: unifiedgosdk.Pointer[float64](-73.4369),
            Longitude: unifiedgosdk.Pointer[float64](97.314),
            MaxNights: unifiedgosdk.Pointer[float64](15.0),
            MaxOccupancy: unifiedgosdk.Pointer[float64](5.0),
            Metadata: []shared.PropertyMetadata{},
            MinNights: unifiedgosdk.Pointer[float64](1.0),
            Name: unifiedgosdk.Pointer("ironclad Loft"),
            Rating: unifiedgosdk.Pointer[float64](4.9),
            ReviewCount: unifiedgosdk.Pointer[float64](343.0),
            StartPriceAmount: unifiedgosdk.Pointer[float64](470.0),
            Timezone: unifiedgosdk.Pointer("America/Los_Angeles"),
            Type: shared.PropertyListingTypeRoom.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-11-01T07:40:44.813Z"),
            WebURL: unifiedgosdk.Pointer("https://oval-junior.info"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyListing != nil {
        switch res.PropertyListing.Mapped.Type {
            case shared.PropertyListingMappedTypeMapOfAny:
                // res.PropertyListing.Mapped.MapOfAny is populated
            case shared.PropertyListingMappedTypeStr:
                // res.PropertyListing.Mapped.Str is populated
            case shared.PropertyListingMappedTypeNumber:
                // res.PropertyListing.Mapped.Number is populated
            case shared.PropertyListingMappedTypeBoolean:
                // res.PropertyListing.Mapped.Boolean is populated
            case shared.PropertyListingMappedTypeArrayOfPropertyListing5:
                // res.PropertyListing.Mapped.ArrayOfPropertyListing5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.UpdatePropertyListingRequest](../../pkg/models/operations/updatepropertylistingrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.UpdatePropertyListingResponse](../../pkg/models/operations/updatepropertylistingresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdatePropertyPayment

Updates the PropertyPayment identified by `id`. Provide the unified PropertyPayment fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updatePropertyPayment" method="put" path="/property/{connection_id}/payment/{id}" example="property_payment" -->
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

    res, err := s.Property.UpdatePropertyPayment(ctx, operations.UpdatePropertyPaymentRequest{
        PropertyPayment: shared.PropertyPayment{
            CreatedAt: types.MustNewTimeFromString("2021-04-12T17:20:54.352Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            ID: unifiedgosdk.Pointer("8742f974-4cc1-499d-b114-68cb9003d408"),
            Metadata: []shared.PropertyMetadata{},
            Method: shared.MethodDebitCard.ToPointer(),
            Notes: unifiedgosdk.Pointer("Velum sequi sumptus acquiro totus cruciamentum conscendo dolor cruciamentum."),
            PaidAt: types.MustNewTimeFromString("2023-12-18T07:11:07.579Z"),
            Status: shared.PropertyPaymentStatusOther.ToPointer(),
            TotalAmount: unifiedgosdk.Pointer[float64](4484.0),
            UpdatedAt: types.MustNewTimeFromString("2021-12-24T10:47:57.010Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyPayment != nil {
        switch res.PropertyPayment.Mapped.Type {
            case shared.PropertyPaymentMappedTypeMapOfAny:
                // res.PropertyPayment.Mapped.MapOfAny is populated
            case shared.PropertyPaymentMappedTypeStr:
                // res.PropertyPayment.Mapped.Str is populated
            case shared.PropertyPaymentMappedTypeNumber:
                // res.PropertyPayment.Mapped.Number is populated
            case shared.PropertyPaymentMappedTypeBoolean:
                // res.PropertyPayment.Mapped.Boolean is populated
            case shared.PropertyPaymentMappedTypeArrayOfPropertyPayment5:
                // res.PropertyPayment.Mapped.ArrayOfPropertyPayment5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.UpdatePropertyPaymentRequest](../../pkg/models/operations/updatepropertypaymentrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.UpdatePropertyPaymentResponse](../../pkg/models/operations/updatepropertypaymentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdatePropertyProspect

Updates the PropertyProspect identified by `id`. Provide the unified PropertyProspect fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updatePropertyProspect" method="put" path="/property/{connection_id}/prospect/{id}" example="property_prospect" -->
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

    res, err := s.Property.UpdatePropertyProspect(ctx, operations.UpdatePropertyProspectRequest{
        PropertyProspect: shared.PropertyProspect{
            CreatedAt: types.MustNewTimeFromString("2020-10-31T22:28:29.008Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            DesiredMoveInAt: types.MustNewTimeFromString("2024-01-28T11:44:15.995Z"),
            Emails: []shared.PropertyEmail{
                shared.PropertyEmail{
                    Email: "kristian.howe@outlook.com",
                    Type: shared.PropertyEmailTypeHome.ToPointer(),
                },
            },
            FirstName: unifiedgosdk.Pointer("Kristian"),
            ID: unifiedgosdk.Pointer("c1fd5abf-443e-4af7-9ddd-bc3980136704"),
            LastName: unifiedgosdk.Pointer("Howe"),
            MaxRentAmount: unifiedgosdk.Pointer[float64](1113.0),
            Metadata: []shared.PropertyMetadata{},
            Name: unifiedgosdk.Pointer("Kristian Howe"),
            Source: unifiedgosdk.Pointer("Walk-in"),
            Status: shared.PropertyProspectStatusLeased.ToPointer(),
            Telephones: []shared.PropertyTelephone{
                shared.PropertyTelephone{
                    Telephone: "+12616412510",
                    Type: shared.PropertyTelephoneTypeMobile.ToPointer(),
                },
            },
            UpdatedAt: types.MustNewTimeFromString("2026-11-20T14:04:56.346Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyProspect != nil {
        switch res.PropertyProspect.Mapped.Type {
            case shared.PropertyProspectMappedTypeMapOfAny:
                // res.PropertyProspect.Mapped.MapOfAny is populated
            case shared.PropertyProspectMappedTypeStr:
                // res.PropertyProspect.Mapped.Str is populated
            case shared.PropertyProspectMappedTypeNumber:
                // res.PropertyProspect.Mapped.Number is populated
            case shared.PropertyProspectMappedTypeBoolean:
                // res.PropertyProspect.Mapped.Boolean is populated
            case shared.PropertyProspectMappedTypeArrayOfPropertyProspect5:
                // res.PropertyProspect.Mapped.ArrayOfPropertyProspect5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.UpdatePropertyProspectRequest](../../pkg/models/operations/updatepropertyprospectrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.UpdatePropertyProspectResponse](../../pkg/models/operations/updatepropertyprospectresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdatePropertyReservation

Updates the PropertyReservation identified by `id`. Provide the unified PropertyReservation fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updatePropertyReservation" method="put" path="/property/{connection_id}/reservation/{id}" example="property_reservation" -->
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

    res, err := s.Property.UpdatePropertyReservation(ctx, operations.UpdatePropertyReservationRequest{
        PropertyReservation: shared.PropertyReservation{
            Adults: unifiedgosdk.Pointer[float64](4.0),
            BalanceAmount: unifiedgosdk.Pointer[float64](2181.6),
            Children: unifiedgosdk.Pointer[float64](2.0),
            ConfirmationCode: unifiedgosdk.Pointer("TDDQ88ZYCY"),
            CreatedAt: types.MustNewTimeFromString("2022-06-03T01:40:03.655Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            EndAt: types.MustNewTimeFromString("2022-10-06T17:17:08.838Z"),
            EstimatedDepartureTime: unifiedgosdk.Pointer("10:00"),
            GuestEmail: unifiedgosdk.Pointer("mariam.metz@hotmail.com"),
            GuestName: unifiedgosdk.Pointer("Mariam Metz"),
            Guests: unifiedgosdk.Pointer[float64](6.0),
            ID: unifiedgosdk.Pointer("a636f5e8-e7b7-4a11-b77c-d19458673647"),
            LineItems: []shared.PropertyLineitem{
                shared.PropertyLineitem{
                    Amount: unifiedgosdk.Pointer[float64](1980.0),
                    Description: unifiedgosdk.Pointer("11 nights"),
                    IsMandatory: unifiedgosdk.Pointer(true),
                    Name: unifiedgosdk.Pointer("Accommodation"),
                    Type: shared.PropertyLineitemTypeBase.ToPointer(),
                },
                shared.PropertyLineitem{
                    Amount: unifiedgosdk.Pointer[float64](162.0),
                    IsMandatory: unifiedgosdk.Pointer(true),
                    Name: unifiedgosdk.Pointer("Cleaning fee"),
                    Type: shared.PropertyLineitemTypeFee.ToPointer(),
                },
                shared.PropertyLineitem{
                    Amount: unifiedgosdk.Pointer[float64](237.6),
                    IsMandatory: unifiedgosdk.Pointer(true),
                    Name: unifiedgosdk.Pointer("Lodging tax"),
                    Type: shared.PropertyLineitemTypeTax.ToPointer(),
                },
                shared.PropertyLineitem{
                    Amount: unifiedgosdk.Pointer[float64](-198.0),
                    IsMandatory: unifiedgosdk.Pointer(false),
                    Name: unifiedgosdk.Pointer("Weekly discount"),
                    Type: shared.PropertyLineitemTypeDiscount.ToPointer(),
                },
            },
            Metadata: []shared.PropertyMetadata{},
            Nights: unifiedgosdk.Pointer[float64](11.0),
            Notes: unifiedgosdk.Pointer("Volva quas trepide vae earum temptatio tertius dedico adfectus veniam."),
            PaidAmount: unifiedgosdk.Pointer[float64](0.0),
            Pets: unifiedgosdk.Pointer[float64](1.0),
            Source: unifiedgosdk.Pointer("Vrbo"),
            StartAt: types.MustNewTimeFromString("2022-09-25T17:17:08.838Z"),
            Status: shared.PropertyReservationStatusPending.ToPointer(),
            TotalAmount: unifiedgosdk.Pointer[float64](2181.6),
            UpdatedAt: types.MustNewTimeFromString("2022-11-22T07:48:27.612Z"),
            WebURL: unifiedgosdk.Pointer("https://winged-lox.name/"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyReservation != nil {
        switch res.PropertyReservation.Mapped.Type {
            case shared.PropertyReservationMappedTypeMapOfAny:
                // res.PropertyReservation.Mapped.MapOfAny is populated
            case shared.PropertyReservationMappedTypeStr:
                // res.PropertyReservation.Mapped.Str is populated
            case shared.PropertyReservationMappedTypeNumber:
                // res.PropertyReservation.Mapped.Number is populated
            case shared.PropertyReservationMappedTypeBoolean:
                // res.PropertyReservation.Mapped.Boolean is populated
            case shared.PropertyReservationMappedTypeArrayOfPropertyReservation5:
                // res.PropertyReservation.Mapped.ArrayOfPropertyReservation5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                      | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                                          | :heavy_check_mark:                                                                                             | The context to use for the request.                                                                            |
| `request`                                                                                                      | [operations.UpdatePropertyReservationRequest](../../pkg/models/operations/updatepropertyreservationrequest.md) | :heavy_check_mark:                                                                                             | The request object to use for the request.                                                                     |
| `opts`                                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                                   | :heavy_minus_sign:                                                                                             | The options for this request.                                                                                  |

### Response

**[*operations.UpdatePropertyReservationResponse](../../pkg/models/operations/updatepropertyreservationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdatePropertyResident

Updates the PropertyResident identified by `id`. Provide the unified PropertyResident fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updatePropertyResident" method="put" path="/property/{connection_id}/resident/{id}" example="property_resident" -->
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

    res, err := s.Property.UpdatePropertyResident(ctx, operations.UpdatePropertyResidentRequest{
        PropertyResident: shared.PropertyResident{
            BalanceAmount: unifiedgosdk.Pointer[float64](1150.0),
            CreatedAt: types.MustNewTimeFromString("2020-07-09T03:49:17.269Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            Emails: []shared.PropertyEmail{
                shared.PropertyEmail{
                    Email: "sallie.daniel@hotmail.com",
                    Type: shared.PropertyEmailTypeHome.ToPointer(),
                },
            },
            FirstName: unifiedgosdk.Pointer("Sallie"),
            ID: unifiedgosdk.Pointer("0a71995c-a1fb-495e-846a-d45383e06d35"),
            LastName: unifiedgosdk.Pointer("Daniel"),
            Metadata: []shared.PropertyMetadata{},
            MoveInAt: types.MustNewTimeFromString("2022-12-15T17:17:10.101Z"),
            Name: unifiedgosdk.Pointer("Sallie Daniel"),
            Notes: unifiedgosdk.Pointer("Ait canto arguo optio ventus adiuvo odio abeo."),
            Status: shared.PropertyResidentStatusOther.ToPointer(),
            Telephones: []shared.PropertyTelephone{
                shared.PropertyTelephone{
                    Telephone: "+13365370073",
                    Type: shared.PropertyTelephoneTypeMobile.ToPointer(),
                },
            },
            Type: shared.PropertyResidentTypeCoResident.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2022-01-02T08:07:55.235Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyResident != nil {
        switch res.PropertyResident.Mapped.Type {
            case shared.PropertyResidentMappedTypeMapOfAny:
                // res.PropertyResident.Mapped.MapOfAny is populated
            case shared.PropertyResidentMappedTypeStr:
                // res.PropertyResident.Mapped.Str is populated
            case shared.PropertyResidentMappedTypeNumber:
                // res.PropertyResident.Mapped.Number is populated
            case shared.PropertyResidentMappedTypeBoolean:
                // res.PropertyResident.Mapped.Boolean is populated
            case shared.PropertyResidentMappedTypeArrayOfPropertyResident5:
                // res.PropertyResident.Mapped.ArrayOfPropertyResident5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.UpdatePropertyResidentRequest](../../pkg/models/operations/updatepropertyresidentrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.UpdatePropertyResidentResponse](../../pkg/models/operations/updatepropertyresidentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdatePropertyReview

Updates the PropertyReview identified by `id`. Provide the unified PropertyReview fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updatePropertyReview" method="put" path="/property/{connection_id}/review/{id}" example="property_review" -->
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

    res, err := s.Property.UpdatePropertyReview(ctx, operations.UpdatePropertyReviewRequest{
        PropertyReview: shared.PropertyReview{
            AuthorName: unifiedgosdk.Pointer("Hilma Volkman"),
            CategoryRatings: []shared.PropertyCategoryrating{
                shared.PropertyCategoryrating{
                    Category: shared.PropertyCategoryratingCategoryCleanliness.ToPointer(),
                    Comment: unifiedgosdk.Pointer("Sum blanditiis terreo adinventitias capitulus dolorem verus studio voluptates temperantia."),
                    Rating: unifiedgosdk.Pointer[float64](5.0),
                },
                shared.PropertyCategoryrating{
                    Category: shared.PropertyCategoryratingCategoryAccuracy.ToPointer(),
                    Comment: unifiedgosdk.Pointer("Avarus caelum curvo utor odit arcesso quisquam."),
                    Rating: unifiedgosdk.Pointer[float64](4.0),
                },
                shared.PropertyCategoryrating{
                    Category: shared.PropertyCategoryratingCategoryCommunication.ToPointer(),
                    Rating: unifiedgosdk.Pointer[float64](1.0),
                },
                shared.PropertyCategoryrating{
                    Category: shared.PropertyCategoryratingCategoryCheckin.ToPointer(),
                    Rating: unifiedgosdk.Pointer[float64](1.0),
                },
                shared.PropertyCategoryrating{
                    Category: shared.PropertyCategoryratingCategoryLocation.ToPointer(),
                    Rating: unifiedgosdk.Pointer[float64](2.0),
                },
                shared.PropertyCategoryrating{
                    Category: shared.PropertyCategoryratingCategoryValue.ToPointer(),
                    Comment: unifiedgosdk.Pointer("Iusto artificiose odit nemo sui."),
                    Rating: unifiedgosdk.Pointer[float64](5.0),
                },
            },
            Content: unifiedgosdk.Pointer("Attonbitus comitatus auditor. Tergo nostrum deleo vomica comprehendo tertius summopere. Apparatus incidunt tabula pauci confido colo fugiat umquam perferendis amitto."),
            CreatedAt: types.MustNewTimeFromString("2022-10-17T11:17:07.682Z"),
            ID: unifiedgosdk.Pointer("c39c3201-5fdc-4d29-bfef-f5929d7ab9d8"),
            IsPublic: unifiedgosdk.Pointer(true),
            Metadata: []shared.PropertyMetadata{},
            PrivateFeedback: unifiedgosdk.Pointer("Patria stella magni."),
            Rating: unifiedgosdk.Pointer[float64](3.0),
            Source: unifiedgosdk.Pointer("Airbnb"),
            UpdatedAt: types.MustNewTimeFromString("2026-04-06T11:14:15.104Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyReview != nil {
        switch res.PropertyReview.Mapped.Type {
            case shared.PropertyReviewMappedTypeMapOfAny:
                // res.PropertyReview.Mapped.MapOfAny is populated
            case shared.PropertyReviewMappedTypeStr:
                // res.PropertyReview.Mapped.Str is populated
            case shared.PropertyReviewMappedTypeNumber:
                // res.PropertyReview.Mapped.Number is populated
            case shared.PropertyReviewMappedTypeBoolean:
                // res.PropertyReview.Mapped.Boolean is populated
            case shared.PropertyReviewMappedTypeArrayOfPropertyReview5:
                // res.PropertyReview.Mapped.ArrayOfPropertyReview5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.UpdatePropertyReviewRequest](../../pkg/models/operations/updatepropertyreviewrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.UpdatePropertyReviewResponse](../../pkg/models/operations/updatepropertyreviewresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdatePropertyUnit

Updates the PropertyUnit identified by `id`. Provide the unified PropertyUnit fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updatePropertyUnit" method="put" path="/property/{connection_id}/unit/{id}" example="property_unit" -->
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

    res, err := s.Property.UpdatePropertyUnit(ctx, operations.UpdatePropertyUnitRequest{
        PropertyUnit: shared.PropertyUnit{
            Amenities: []string{
                "Dishwasher",
                "In-unit laundry",
                "Balcony",
            },
            Bathrooms: unifiedgosdk.Pointer[float64](3.0),
            Bedrooms: unifiedgosdk.Pointer[float64](2.0),
            CreatedAt: types.MustNewTimeFromString("2022-05-30T23:01:41.452Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            Description: unifiedgosdk.Pointer("Conqueror optio vix fuga voveo."),
            Floor: unifiedgosdk.Pointer("2"),
            ID: unifiedgosdk.Pointer("7cd27031-0132-4b03-9cbf-58fd7d4b8cf0"),
            ImageUrls: []string{},
            IsAvailable: unifiedgosdk.Pointer(false),
            MarketRentAmount: unifiedgosdk.Pointer[float64](3829.0),
            Metadata: []shared.PropertyMetadata{},
            Name: unifiedgosdk.Pointer("1946"),
            SquareFeet: unifiedgosdk.Pointer[float64](598.0),
            Status: shared.PropertyUnitStatusUnavailable.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-04-29T11:39:27.225Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyUnit != nil {
        switch res.PropertyUnit.Mapped.Type {
            case shared.PropertyUnitMappedTypeMapOfAny:
                // res.PropertyUnit.Mapped.MapOfAny is populated
            case shared.PropertyUnitMappedTypeStr:
                // res.PropertyUnit.Mapped.Str is populated
            case shared.PropertyUnitMappedTypeNumber:
                // res.PropertyUnit.Mapped.Number is populated
            case shared.PropertyUnitMappedTypeBoolean:
                // res.PropertyUnit.Mapped.Boolean is populated
            case shared.PropertyUnitMappedTypeArrayOfPropertyUnit5:
                // res.PropertyUnit.Mapped.ArrayOfPropertyUnit5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.UpdatePropertyUnitRequest](../../pkg/models/operations/updatepropertyunitrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.UpdatePropertyUnitResponse](../../pkg/models/operations/updatepropertyunitresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdatePropertyWorkorder

Updates the PropertyWorkorder identified by `id`. Provide the unified PropertyWorkorder fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updatePropertyWorkorder" method="put" path="/property/{connection_id}/workorder/{id}" example="property_workorder" -->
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

    res, err := s.Property.UpdatePropertyWorkorder(ctx, operations.UpdatePropertyWorkorderRequest{
        PropertyWorkorder: shared.PropertyWorkorder{
            Category: unifiedgosdk.Pointer("General"),
            CompletedAt: types.MustNewTimeFromString("2021-12-17T02:01:33.369Z"),
            CostAmount: unifiedgosdk.Pointer[float64](1363.0),
            CreatedAt: types.MustNewTimeFromString("2020-02-29T13:01:14.602Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            Description: unifiedgosdk.Pointer("Substantia confido accommodo verumtamen valetudo numquam."),
            DueAt: types.MustNewTimeFromString("2024-01-05T21:50:39.334Z"),
            ID: unifiedgosdk.Pointer("10bdc378-b215-44b7-917d-dffc5abf82ad"),
            IsEntryPermitted: unifiedgosdk.Pointer(false),
            Metadata: []shared.PropertyMetadata{},
            Name: unifiedgosdk.Pointer("Broken dishwasher"),
            Priority: shared.PriorityHigh.ToPointer(),
            ScheduledAt: types.MustNewTimeFromString("2024-01-02T03:43:37.840Z"),
            Status: shared.PropertyWorkorderStatusCompleted.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2020-11-29T15:37:04.378Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PropertyWorkorder != nil {
        switch res.PropertyWorkorder.Mapped.Type {
            case shared.PropertyWorkorderMappedTypeMapOfAny:
                // res.PropertyWorkorder.Mapped.MapOfAny is populated
            case shared.PropertyWorkorderMappedTypeStr:
                // res.PropertyWorkorder.Mapped.Str is populated
            case shared.PropertyWorkorderMappedTypeNumber:
                // res.PropertyWorkorder.Mapped.Number is populated
            case shared.PropertyWorkorderMappedTypeBoolean:
                // res.PropertyWorkorder.Mapped.Boolean is populated
            case shared.PropertyWorkorderMappedTypeArrayOfPropertyWorkorder5:
                // res.PropertyWorkorder.Mapped.ArrayOfPropertyWorkorder5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                      | :heavy_check_mark:                                                                                         | The context to use for the request.                                                                        |
| `request`                                                                                                  | [operations.UpdatePropertyWorkorderRequest](../../pkg/models/operations/updatepropertyworkorderrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.UpdatePropertyWorkorderResponse](../../pkg/models/operations/updatepropertyworkorderresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |