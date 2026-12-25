# Building

## Overview

### Available Operations

* [CreatePropertyBuilding](#createpropertybuilding) - Create a building
* [GetPropertyBuilding](#getpropertybuilding) - Retrieve a building
* [ListPropertyBuildings](#listpropertybuildings) - List all buildings
* [PatchPropertyBuilding](#patchpropertybuilding) - Update a building
* [RemovePropertyBuilding](#removepropertybuilding) - Remove a building
* [UpdatePropertyBuilding](#updatepropertybuilding) - Update a building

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

    res, err := s.Building.CreatePropertyBuilding(ctx, operations.CreatePropertyBuildingRequest{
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
            ID: unifiedgosdk.Pointer("a1298434-a8c4-45df-8e2b-8050b9e6428b"),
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
            UpdatedAt: types.MustNewTimeFromString("2026-10-09T11:38:52.668Z"),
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

    res, err := s.Building.GetPropertyBuilding(ctx, operations.GetPropertyBuildingRequest{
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

    res, err := s.Building.ListPropertyBuildings(ctx, operations.ListPropertyBuildingsRequest{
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

    res, err := s.Building.PatchPropertyBuilding(ctx, operations.PatchPropertyBuildingRequest{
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
            ID: unifiedgosdk.Pointer("22946110-2913-45c0-9f0f-29132ede86dd"),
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
            UpdatedAt: types.MustNewTimeFromString("2026-10-09T11:38:52.677Z"),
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

    res, err := s.Building.RemovePropertyBuilding(ctx, operations.RemovePropertyBuildingRequest{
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

    res, err := s.Building.UpdatePropertyBuilding(ctx, operations.UpdatePropertyBuildingRequest{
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
            ID: unifiedgosdk.Pointer("22946110-2913-45c0-9f0f-29132ede86dd"),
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
            UpdatedAt: types.MustNewTimeFromString("2026-10-09T11:38:52.677Z"),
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