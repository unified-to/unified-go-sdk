# Organization

## Overview

### Available Operations

* [CreateAdsOrganization](#createadsorganization) - Create an organization
* [CreateGenaiOrganization](#creategenaiorganization) - Create an organization
* [CreateRepoOrganization](#createrepoorganization) - Create an organization
* [GetAccountingOrganization](#getaccountingorganization) - Retrieve an organization
* [GetAdsOrganization](#getadsorganization) - Retrieve an organization
* [GetGenaiOrganization](#getgenaiorganization) - Retrieve an organization
* [GetRepoOrganization](#getrepoorganization) - Retrieve an organization
* [ListAccountingOrganizations](#listaccountingorganizations) - List all organizations
* [ListAdsOrganizations](#listadsorganizations) - List all organizations
* [ListGenaiOrganizations](#listgenaiorganizations) - List all organizations
* [ListRepoOrganizations](#listrepoorganizations) - List all organizations
* [PatchAdsOrganization](#patchadsorganization) - Update an organization
* [PatchGenaiOrganization](#patchgenaiorganization) - Update an organization
* [PatchRepoOrganization](#patchrepoorganization) - Update an organization
* [RemoveAdsOrganization](#removeadsorganization) - Remove an organization
* [RemoveGenaiOrganization](#removegenaiorganization) - Remove an organization
* [RemoveRepoOrganization](#removerepoorganization) - Remove an organization
* [UpdateAdsOrganization](#updateadsorganization) - Update an organization
* [UpdateGenaiOrganization](#updategenaiorganization) - Update an organization
* [UpdateRepoOrganization](#updaterepoorganization) - Update an organization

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

    res, err := s.Organization.CreateAdsOrganization(ctx, operations.CreateAdsOrganizationRequest{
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

## CreateGenaiOrganization

Creates a GenaiOrganization. Provide the unified GenaiOrganization fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created GenaiOrganization.

### Example Usage

<!-- UsageSnippet language="go" operationID="createGenaiOrganization" method="post" path="/genai/{connection_id}/organization" example="genai_organization" -->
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

    res, err := s.Organization.CreateGenaiOrganization(ctx, operations.CreateGenaiOrganizationRequest{
        GenaiOrganization: shared.GenaiOrganization{
            CreatedAt: types.MustNewTimeFromString("2020-10-27T16:03:47.122Z"),
            Description: unifiedgosdk.Pointer("Subito teneo arbor."),
            ID: unifiedgosdk.Pointer("de494ab7-475f-4e2b-8416-6258c5886254"),
            IsActive: unifiedgosdk.Pointer(false),
            Name: unifiedgosdk.Pointer("yum yuck"),
            UpdatedAt: types.MustNewTimeFromString("2023-02-20T04:45:43.185Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.GenaiOrganization != nil {
        switch res.GenaiOrganization.Mapped.Type {
            case shared.GenaiOrganizationMappedTypeMapOfAny:
                // res.GenaiOrganization.Mapped.MapOfAny is populated
            case shared.GenaiOrganizationMappedTypeStr:
                // res.GenaiOrganization.Mapped.Str is populated
            case shared.GenaiOrganizationMappedTypeNumber:
                // res.GenaiOrganization.Mapped.Number is populated
            case shared.GenaiOrganizationMappedTypeBoolean:
                // res.GenaiOrganization.Mapped.Boolean is populated
            case shared.GenaiOrganizationMappedTypeArrayOfGenaiOrganization5:
                // res.GenaiOrganization.Mapped.ArrayOfGenaiOrganization5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                      | :heavy_check_mark:                                                                                         | The context to use for the request.                                                                        |
| `request`                                                                                                  | [operations.CreateGenaiOrganizationRequest](../../pkg/models/operations/creategenaiorganizationrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.CreateGenaiOrganizationResponse](../../pkg/models/operations/creategenaiorganizationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreateRepoOrganization

Creates a RepoOrganization. Provide the unified RepoOrganization fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created RepoOrganization.

### Example Usage

<!-- UsageSnippet language="go" operationID="createRepoOrganization" method="post" path="/repo/{connection_id}/organization" example="repo_organization" -->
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

    res, err := s.Organization.CreateRepoOrganization(ctx, operations.CreateRepoOrganizationRequest{
        RepoOrganization: shared.RepoOrganization{
            AvatarURL: unifiedgosdk.Pointer("https://picsum.photos/seed/lrhLYL/442/3048"),
            CreatedAt: types.MustNewTimeFromString("2022-07-07T00:18:40.748Z"),
            Description: unifiedgosdk.Pointer("Stella coniuratio."),
            ID: unifiedgosdk.Pointer("4d2d7bb2-7ded-4ce2-bc69-6065f7f35332"),
            Metadata: []shared.RepoMetadata{},
            Name: unifiedgosdk.Pointer("Reilly, Schamberger and Dickens"),
            UpdatedAt: types.MustNewTimeFromString("2023-09-07T21:27:50.520Z"),
            WebURL: unifiedgosdk.Pointer("https://authorized-convection.name/"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.RepoOrganization != nil {
        switch res.RepoOrganization.Mapped.Type {
            case shared.RepoOrganizationMappedTypeMapOfAny:
                // res.RepoOrganization.Mapped.MapOfAny is populated
            case shared.RepoOrganizationMappedTypeStr:
                // res.RepoOrganization.Mapped.Str is populated
            case shared.RepoOrganizationMappedTypeNumber:
                // res.RepoOrganization.Mapped.Number is populated
            case shared.RepoOrganizationMappedTypeBoolean:
                // res.RepoOrganization.Mapped.Boolean is populated
            case shared.RepoOrganizationMappedTypeArrayOfRepoOrganization5:
                // res.RepoOrganization.Mapped.ArrayOfRepoOrganization5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.CreateRepoOrganizationRequest](../../pkg/models/operations/createrepoorganizationrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.CreateRepoOrganizationResponse](../../pkg/models/operations/createrepoorganizationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetAccountingOrganization

Retrieves a single AccountingOrganization by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getAccountingOrganization" method="get" path="/accounting/{connection_id}/organization/{id}" -->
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

    res, err := s.Organization.GetAccountingOrganization(ctx, operations.GetAccountingOrganizationRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AccountingOrganization != nil {
        switch res.AccountingOrganization.Mapped.Type {
            case shared.AccountingOrganizationMappedTypeMapOfAny:
                // res.AccountingOrganization.Mapped.MapOfAny is populated
            case shared.AccountingOrganizationMappedTypeStr:
                // res.AccountingOrganization.Mapped.Str is populated
            case shared.AccountingOrganizationMappedTypeNumber:
                // res.AccountingOrganization.Mapped.Number is populated
            case shared.AccountingOrganizationMappedTypeBoolean:
                // res.AccountingOrganization.Mapped.Boolean is populated
            case shared.AccountingOrganizationMappedTypeArrayOfAccountingOrganization5:
                // res.AccountingOrganization.Mapped.ArrayOfAccountingOrganization5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                      | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                                          | :heavy_check_mark:                                                                                             | The context to use for the request.                                                                            |
| `request`                                                                                                      | [operations.GetAccountingOrganizationRequest](../../pkg/models/operations/getaccountingorganizationrequest.md) | :heavy_check_mark:                                                                                             | The request object to use for the request.                                                                     |
| `opts`                                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                                   | :heavy_minus_sign:                                                                                             | The options for this request.                                                                                  |

### Response

**[*operations.GetAccountingOrganizationResponse](../../pkg/models/operations/getaccountingorganizationresponse.md), error**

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

    res, err := s.Organization.GetAdsOrganization(ctx, operations.GetAdsOrganizationRequest{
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

## GetGenaiOrganization

Retrieves a single GenaiOrganization by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getGenaiOrganization" method="get" path="/genai/{connection_id}/organization/{id}" -->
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

    res, err := s.Organization.GetGenaiOrganization(ctx, operations.GetGenaiOrganizationRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.GenaiOrganization != nil {
        switch res.GenaiOrganization.Mapped.Type {
            case shared.GenaiOrganizationMappedTypeMapOfAny:
                // res.GenaiOrganization.Mapped.MapOfAny is populated
            case shared.GenaiOrganizationMappedTypeStr:
                // res.GenaiOrganization.Mapped.Str is populated
            case shared.GenaiOrganizationMappedTypeNumber:
                // res.GenaiOrganization.Mapped.Number is populated
            case shared.GenaiOrganizationMappedTypeBoolean:
                // res.GenaiOrganization.Mapped.Boolean is populated
            case shared.GenaiOrganizationMappedTypeArrayOfGenaiOrganization5:
                // res.GenaiOrganization.Mapped.ArrayOfGenaiOrganization5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.GetGenaiOrganizationRequest](../../pkg/models/operations/getgenaiorganizationrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.GetGenaiOrganizationResponse](../../pkg/models/operations/getgenaiorganizationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetRepoOrganization

Retrieves a single RepoOrganization by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getRepoOrganization" method="get" path="/repo/{connection_id}/organization/{id}" -->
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

    res, err := s.Organization.GetRepoOrganization(ctx, operations.GetRepoOrganizationRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.RepoOrganization != nil {
        switch res.RepoOrganization.Mapped.Type {
            case shared.RepoOrganizationMappedTypeMapOfAny:
                // res.RepoOrganization.Mapped.MapOfAny is populated
            case shared.RepoOrganizationMappedTypeStr:
                // res.RepoOrganization.Mapped.Str is populated
            case shared.RepoOrganizationMappedTypeNumber:
                // res.RepoOrganization.Mapped.Number is populated
            case shared.RepoOrganizationMappedTypeBoolean:
                // res.RepoOrganization.Mapped.Boolean is populated
            case shared.RepoOrganizationMappedTypeArrayOfRepoOrganization5:
                // res.RepoOrganization.Mapped.ArrayOfRepoOrganization5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.GetRepoOrganizationRequest](../../pkg/models/operations/getrepoorganizationrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.GetRepoOrganizationResponse](../../pkg/models/operations/getrepoorganizationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListAccountingOrganizations

Returns a list of AccountingOrganizations. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listAccountingOrganizations" method="get" path="/accounting/{connection_id}/organization" -->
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

    res, err := s.Organization.ListAccountingOrganizations(ctx, operations.ListAccountingOrganizationsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AccountingOrganizations != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                          | Type                                                                                                               | Required                                                                                                           | Description                                                                                                        |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                                              | :heavy_check_mark:                                                                                                 | The context to use for the request.                                                                                |
| `request`                                                                                                          | [operations.ListAccountingOrganizationsRequest](../../pkg/models/operations/listaccountingorganizationsrequest.md) | :heavy_check_mark:                                                                                                 | The request object to use for the request.                                                                         |
| `opts`                                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                                       | :heavy_minus_sign:                                                                                                 | The options for this request.                                                                                      |

### Response

**[*operations.ListAccountingOrganizationsResponse](../../pkg/models/operations/listaccountingorganizationsresponse.md), error**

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

    res, err := s.Organization.ListAdsOrganizations(ctx, operations.ListAdsOrganizationsRequest{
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

## ListGenaiOrganizations

Returns a list of GenaiOrganizations. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listGenaiOrganizations" method="get" path="/genai/{connection_id}/organization" -->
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

    res, err := s.Organization.ListGenaiOrganizations(ctx, operations.ListGenaiOrganizationsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.GenaiOrganizations != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.ListGenaiOrganizationsRequest](../../pkg/models/operations/listgenaiorganizationsrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.ListGenaiOrganizationsResponse](../../pkg/models/operations/listgenaiorganizationsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListRepoOrganizations

Returns a list of RepoOrganizations. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listRepoOrganizations" method="get" path="/repo/{connection_id}/organization" -->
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

    res, err := s.Organization.ListRepoOrganizations(ctx, operations.ListRepoOrganizationsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.RepoOrganizations != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.ListRepoOrganizationsRequest](../../pkg/models/operations/listrepoorganizationsrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.ListRepoOrganizationsResponse](../../pkg/models/operations/listrepoorganizationsresponse.md), error**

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

    res, err := s.Organization.PatchAdsOrganization(ctx, operations.PatchAdsOrganizationRequest{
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

## PatchGenaiOrganization

Updates the GenaiOrganization identified by `id`. Provide the unified GenaiOrganization fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchGenaiOrganization" method="patch" path="/genai/{connection_id}/organization/{id}" example="genai_organization" -->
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

    res, err := s.Organization.PatchGenaiOrganization(ctx, operations.PatchGenaiOrganizationRequest{
        GenaiOrganization: shared.GenaiOrganization{
            CreatedAt: types.MustNewTimeFromString("2020-10-27T16:03:47.122Z"),
            Description: unifiedgosdk.Pointer("Subito teneo arbor."),
            ID: unifiedgosdk.Pointer("b45f63d9-669e-431d-aa41-9a1d476ad11d"),
            IsActive: unifiedgosdk.Pointer(false),
            Name: unifiedgosdk.Pointer("yum yuck"),
            UpdatedAt: types.MustNewTimeFromString("2023-02-20T04:45:43.186Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.GenaiOrganization != nil {
        switch res.GenaiOrganization.Mapped.Type {
            case shared.GenaiOrganizationMappedTypeMapOfAny:
                // res.GenaiOrganization.Mapped.MapOfAny is populated
            case shared.GenaiOrganizationMappedTypeStr:
                // res.GenaiOrganization.Mapped.Str is populated
            case shared.GenaiOrganizationMappedTypeNumber:
                // res.GenaiOrganization.Mapped.Number is populated
            case shared.GenaiOrganizationMappedTypeBoolean:
                // res.GenaiOrganization.Mapped.Boolean is populated
            case shared.GenaiOrganizationMappedTypeArrayOfGenaiOrganization5:
                // res.GenaiOrganization.Mapped.ArrayOfGenaiOrganization5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.PatchGenaiOrganizationRequest](../../pkg/models/operations/patchgenaiorganizationrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.PatchGenaiOrganizationResponse](../../pkg/models/operations/patchgenaiorganizationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchRepoOrganization

Updates the RepoOrganization identified by `id`. Provide the unified RepoOrganization fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchRepoOrganization" method="patch" path="/repo/{connection_id}/organization/{id}" example="repo_organization" -->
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

    res, err := s.Organization.PatchRepoOrganization(ctx, operations.PatchRepoOrganizationRequest{
        RepoOrganization: shared.RepoOrganization{
            AvatarURL: unifiedgosdk.Pointer("https://picsum.photos/seed/lrhLYL/442/3048"),
            CreatedAt: types.MustNewTimeFromString("2022-07-07T00:18:40.748Z"),
            Description: unifiedgosdk.Pointer("Stella coniuratio."),
            ID: unifiedgosdk.Pointer("9f78bc42-a96a-40d8-9cf7-abaa3c71023b"),
            Metadata: []shared.RepoMetadata{},
            Name: unifiedgosdk.Pointer("Reilly, Schamberger and Dickens"),
            UpdatedAt: types.MustNewTimeFromString("2023-09-07T21:27:50.521Z"),
            WebURL: unifiedgosdk.Pointer("https://authorized-convection.name/"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.RepoOrganization != nil {
        switch res.RepoOrganization.Mapped.Type {
            case shared.RepoOrganizationMappedTypeMapOfAny:
                // res.RepoOrganization.Mapped.MapOfAny is populated
            case shared.RepoOrganizationMappedTypeStr:
                // res.RepoOrganization.Mapped.Str is populated
            case shared.RepoOrganizationMappedTypeNumber:
                // res.RepoOrganization.Mapped.Number is populated
            case shared.RepoOrganizationMappedTypeBoolean:
                // res.RepoOrganization.Mapped.Boolean is populated
            case shared.RepoOrganizationMappedTypeArrayOfRepoOrganization5:
                // res.RepoOrganization.Mapped.ArrayOfRepoOrganization5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.PatchRepoOrganizationRequest](../../pkg/models/operations/patchrepoorganizationrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.PatchRepoOrganizationResponse](../../pkg/models/operations/patchrepoorganizationresponse.md), error**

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

    res, err := s.Organization.RemoveAdsOrganization(ctx, operations.RemoveAdsOrganizationRequest{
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

## RemoveGenaiOrganization

Deletes the GenaiOrganization identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeGenaiOrganization" method="delete" path="/genai/{connection_id}/organization/{id}" -->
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

    res, err := s.Organization.RemoveGenaiOrganization(ctx, operations.RemoveGenaiOrganizationRequest{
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
| `request`                                                                                                  | [operations.RemoveGenaiOrganizationRequest](../../pkg/models/operations/removegenaiorganizationrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.RemoveGenaiOrganizationResponse](../../pkg/models/operations/removegenaiorganizationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveRepoOrganization

Deletes the RepoOrganization identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeRepoOrganization" method="delete" path="/repo/{connection_id}/organization/{id}" -->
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

    res, err := s.Organization.RemoveRepoOrganization(ctx, operations.RemoveRepoOrganizationRequest{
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
| `request`                                                                                                | [operations.RemoveRepoOrganizationRequest](../../pkg/models/operations/removerepoorganizationrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.RemoveRepoOrganizationResponse](../../pkg/models/operations/removerepoorganizationresponse.md), error**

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

    res, err := s.Organization.UpdateAdsOrganization(ctx, operations.UpdateAdsOrganizationRequest{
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

## UpdateGenaiOrganization

Updates the GenaiOrganization identified by `id`. Provide the unified GenaiOrganization fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateGenaiOrganization" method="put" path="/genai/{connection_id}/organization/{id}" example="genai_organization" -->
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

    res, err := s.Organization.UpdateGenaiOrganization(ctx, operations.UpdateGenaiOrganizationRequest{
        GenaiOrganization: shared.GenaiOrganization{
            CreatedAt: types.MustNewTimeFromString("2020-10-27T16:03:47.122Z"),
            Description: unifiedgosdk.Pointer("Subito teneo arbor."),
            ID: unifiedgosdk.Pointer("b45f63d9-669e-431d-aa41-9a1d476ad11d"),
            IsActive: unifiedgosdk.Pointer(false),
            Name: unifiedgosdk.Pointer("yum yuck"),
            UpdatedAt: types.MustNewTimeFromString("2023-02-20T04:45:43.186Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.GenaiOrganization != nil {
        switch res.GenaiOrganization.Mapped.Type {
            case shared.GenaiOrganizationMappedTypeMapOfAny:
                // res.GenaiOrganization.Mapped.MapOfAny is populated
            case shared.GenaiOrganizationMappedTypeStr:
                // res.GenaiOrganization.Mapped.Str is populated
            case shared.GenaiOrganizationMappedTypeNumber:
                // res.GenaiOrganization.Mapped.Number is populated
            case shared.GenaiOrganizationMappedTypeBoolean:
                // res.GenaiOrganization.Mapped.Boolean is populated
            case shared.GenaiOrganizationMappedTypeArrayOfGenaiOrganization5:
                // res.GenaiOrganization.Mapped.ArrayOfGenaiOrganization5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                      | :heavy_check_mark:                                                                                         | The context to use for the request.                                                                        |
| `request`                                                                                                  | [operations.UpdateGenaiOrganizationRequest](../../pkg/models/operations/updategenaiorganizationrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.UpdateGenaiOrganizationResponse](../../pkg/models/operations/updategenaiorganizationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateRepoOrganization

Updates the RepoOrganization identified by `id`. Provide the unified RepoOrganization fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateRepoOrganization" method="put" path="/repo/{connection_id}/organization/{id}" example="repo_organization" -->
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

    res, err := s.Organization.UpdateRepoOrganization(ctx, operations.UpdateRepoOrganizationRequest{
        RepoOrganization: shared.RepoOrganization{
            AvatarURL: unifiedgosdk.Pointer("https://picsum.photos/seed/lrhLYL/442/3048"),
            CreatedAt: types.MustNewTimeFromString("2022-07-07T00:18:40.748Z"),
            Description: unifiedgosdk.Pointer("Stella coniuratio."),
            ID: unifiedgosdk.Pointer("9f78bc42-a96a-40d8-9cf7-abaa3c71023b"),
            Metadata: []shared.RepoMetadata{},
            Name: unifiedgosdk.Pointer("Reilly, Schamberger and Dickens"),
            UpdatedAt: types.MustNewTimeFromString("2023-09-07T21:27:50.521Z"),
            WebURL: unifiedgosdk.Pointer("https://authorized-convection.name/"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.RepoOrganization != nil {
        switch res.RepoOrganization.Mapped.Type {
            case shared.RepoOrganizationMappedTypeMapOfAny:
                // res.RepoOrganization.Mapped.MapOfAny is populated
            case shared.RepoOrganizationMappedTypeStr:
                // res.RepoOrganization.Mapped.Str is populated
            case shared.RepoOrganizationMappedTypeNumber:
                // res.RepoOrganization.Mapped.Number is populated
            case shared.RepoOrganizationMappedTypeBoolean:
                // res.RepoOrganization.Mapped.Boolean is populated
            case shared.RepoOrganizationMappedTypeArrayOfRepoOrganization5:
                // res.RepoOrganization.Mapped.ArrayOfRepoOrganization5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.UpdateRepoOrganizationRequest](../../pkg/models/operations/updaterepoorganizationrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.UpdateRepoOrganizationResponse](../../pkg/models/operations/updaterepoorganizationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |