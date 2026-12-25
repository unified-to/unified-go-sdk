# Lease

## Overview

### Available Operations

* [CreatePropertyLease](#createpropertylease) - Create a lease
* [GetPropertyLease](#getpropertylease) - Retrieve a lease
* [ListPropertyLeases](#listpropertyleases) - List all leases
* [PatchPropertyLease](#patchpropertylease) - Update a lease
* [RemovePropertyLease](#removepropertylease) - Remove a lease
* [UpdatePropertyLease](#updatepropertylease) - Update a lease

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

    res, err := s.Lease.CreatePropertyLease(ctx, operations.CreatePropertyLeaseRequest{
        PropertyLease: shared.PropertyLease{
            BalanceAmount: unifiedgosdk.Pointer[float64](0.0),
            CreatedAt: types.MustNewTimeFromString("2023-06-18T17:26:45.443Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            EndAt: types.MustNewTimeFromString("2023-10-11T17:49:50.467Z"),
            ID: unifiedgosdk.Pointer("eba63745-f259-450c-a04d-f0877472ac87"),
            IsMonthToMonth: unifiedgosdk.Pointer(true),
            Metadata: []shared.PropertyMetadata{},
            MoveInAt: types.MustNewTimeFromString("2022-10-11T17:49:50.467Z"),
            Notes: unifiedgosdk.Pointer("Ascisco aliquam vulariter brevis amissio."),
            RentAmount: unifiedgosdk.Pointer[float64](974.0),
            StartAt: types.MustNewTimeFromString("2022-10-11T17:49:50.467Z"),
            Status: shared.PropertyLeaseStatusActive.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-01-27T16:21:16.755Z"),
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

    res, err := s.Lease.GetPropertyLease(ctx, operations.GetPropertyLeaseRequest{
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

    res, err := s.Lease.ListPropertyLeases(ctx, operations.ListPropertyLeasesRequest{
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

    res, err := s.Lease.PatchPropertyLease(ctx, operations.PatchPropertyLeaseRequest{
        PropertyLease: shared.PropertyLease{
            BalanceAmount: unifiedgosdk.Pointer[float64](0.0),
            CreatedAt: types.MustNewTimeFromString("2023-06-18T17:26:45.443Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            EndAt: types.MustNewTimeFromString("2023-10-11T17:49:50.467Z"),
            ID: unifiedgosdk.Pointer("5a5ec5d6-dee4-4c2b-98d2-57c7646e541e"),
            IsMonthToMonth: unifiedgosdk.Pointer(true),
            Metadata: []shared.PropertyMetadata{},
            MoveInAt: types.MustNewTimeFromString("2022-10-11T17:49:50.467Z"),
            Notes: unifiedgosdk.Pointer("Ascisco aliquam vulariter brevis amissio."),
            RentAmount: unifiedgosdk.Pointer[float64](974.0),
            StartAt: types.MustNewTimeFromString("2022-10-11T17:49:50.467Z"),
            Status: shared.PropertyLeaseStatusActive.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-01-27T16:21:16.756Z"),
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

    res, err := s.Lease.RemovePropertyLease(ctx, operations.RemovePropertyLeaseRequest{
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

    res, err := s.Lease.UpdatePropertyLease(ctx, operations.UpdatePropertyLeaseRequest{
        PropertyLease: shared.PropertyLease{
            BalanceAmount: unifiedgosdk.Pointer[float64](0.0),
            CreatedAt: types.MustNewTimeFromString("2023-06-18T17:26:45.443Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            EndAt: types.MustNewTimeFromString("2023-10-11T17:49:50.467Z"),
            ID: unifiedgosdk.Pointer("5a5ec5d6-dee4-4c2b-98d2-57c7646e541e"),
            IsMonthToMonth: unifiedgosdk.Pointer(true),
            Metadata: []shared.PropertyMetadata{},
            MoveInAt: types.MustNewTimeFromString("2022-10-11T17:49:50.467Z"),
            Notes: unifiedgosdk.Pointer("Ascisco aliquam vulariter brevis amissio."),
            RentAmount: unifiedgosdk.Pointer[float64](974.0),
            StartAt: types.MustNewTimeFromString("2022-10-11T17:49:50.467Z"),
            Status: shared.PropertyLeaseStatusActive.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-01-27T16:21:16.756Z"),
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