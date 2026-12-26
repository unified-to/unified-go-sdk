# Prospect

## Overview

### Available Operations

* [CreatePropertyProspect](#createpropertyprospect) - Create a prospect
* [GetPropertyProspect](#getpropertyprospect) - Retrieve a prospect
* [ListPropertyProspects](#listpropertyprospects) - List all prospects
* [PatchPropertyProspect](#patchpropertyprospect) - Update a prospect
* [RemovePropertyProspect](#removepropertyprospect) - Remove a prospect
* [UpdatePropertyProspect](#updatepropertyprospect) - Update a prospect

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

    res, err := s.Prospect.CreatePropertyProspect(ctx, operations.CreatePropertyProspectRequest{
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

    res, err := s.Prospect.GetPropertyProspect(ctx, operations.GetPropertyProspectRequest{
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

    res, err := s.Prospect.ListPropertyProspects(ctx, operations.ListPropertyProspectsRequest{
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

    res, err := s.Prospect.PatchPropertyProspect(ctx, operations.PatchPropertyProspectRequest{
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

    res, err := s.Prospect.RemovePropertyProspect(ctx, operations.RemovePropertyProspectRequest{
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

    res, err := s.Prospect.UpdatePropertyProspect(ctx, operations.UpdatePropertyProspectRequest{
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