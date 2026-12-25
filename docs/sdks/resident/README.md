# Resident

## Overview

### Available Operations

* [CreatePropertyResident](#createpropertyresident) - Create a resident
* [GetPropertyResident](#getpropertyresident) - Retrieve a resident
* [ListPropertyResidents](#listpropertyresidents) - List all residents
* [PatchPropertyResident](#patchpropertyresident) - Update a resident
* [RemovePropertyResident](#removepropertyresident) - Remove a resident
* [UpdatePropertyResident](#updatepropertyresident) - Update a resident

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

    res, err := s.Resident.CreatePropertyResident(ctx, operations.CreatePropertyResidentRequest{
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
            ID: unifiedgosdk.Pointer("d700f864-3124-4500-ae76-46781669f974"),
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
            UpdatedAt: types.MustNewTimeFromString("2022-01-02T02:50:46.889Z"),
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

    res, err := s.Resident.GetPropertyResident(ctx, operations.GetPropertyResidentRequest{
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

    res, err := s.Resident.ListPropertyResidents(ctx, operations.ListPropertyResidentsRequest{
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

    res, err := s.Resident.PatchPropertyResident(ctx, operations.PatchPropertyResidentRequest{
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
            ID: unifiedgosdk.Pointer("ea481e95-269b-410a-a655-28c87a3afd49"),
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
            UpdatedAt: types.MustNewTimeFromString("2022-01-02T02:50:46.892Z"),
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

    res, err := s.Resident.RemovePropertyResident(ctx, operations.RemovePropertyResidentRequest{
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

    res, err := s.Resident.UpdatePropertyResident(ctx, operations.UpdatePropertyResidentRequest{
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
            ID: unifiedgosdk.Pointer("ea481e95-269b-410a-a655-28c87a3afd49"),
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
            UpdatedAt: types.MustNewTimeFromString("2022-01-02T02:50:46.892Z"),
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