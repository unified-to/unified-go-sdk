# Unit

## Overview

### Available Operations

* [CreatePropertyUnit](#createpropertyunit) - Create an unit
* [GetPropertyUnit](#getpropertyunit) - Retrieve an unit
* [ListPropertyUnits](#listpropertyunits) - List all units
* [PatchPropertyUnit](#patchpropertyunit) - Update an unit
* [RemovePropertyUnit](#removepropertyunit) - Remove an unit
* [UpdatePropertyUnit](#updatepropertyunit) - Update an unit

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

    res, err := s.Unit.CreatePropertyUnit(ctx, operations.CreatePropertyUnitRequest{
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

    res, err := s.Unit.GetPropertyUnit(ctx, operations.GetPropertyUnitRequest{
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

    res, err := s.Unit.ListPropertyUnits(ctx, operations.ListPropertyUnitsRequest{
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

    res, err := s.Unit.PatchPropertyUnit(ctx, operations.PatchPropertyUnitRequest{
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

    res, err := s.Unit.RemovePropertyUnit(ctx, operations.RemovePropertyUnitRequest{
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

    res, err := s.Unit.UpdatePropertyUnit(ctx, operations.UpdatePropertyUnitRequest{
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