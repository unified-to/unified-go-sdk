# Taxonomy

## Overview

### Available Operations

* [CreateHrisTaxonomy](#createhristaxonomy) - Create a taxonomy
* [GetHrisTaxonomy](#gethristaxonomy) - Retrieve a taxonomy
* [ListCrmTaxonomies](#listcrmtaxonomies) - List all taxonomies
* [ListHrisTaxonomies](#listhristaxonomies) - List all taxonomies
* [PatchHrisTaxonomy](#patchhristaxonomy) - Update a taxonomy
* [RemoveHrisTaxonomy](#removehristaxonomy) - Remove a taxonomy
* [UpdateHrisTaxonomy](#updatehristaxonomy) - Update a taxonomy

## CreateHrisTaxonomy

Creates a HrisTaxonomy. Provide the unified HrisTaxonomy fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created HrisTaxonomy.

### Example Usage

<!-- UsageSnippet language="go" operationID="createHrisTaxonomy" method="post" path="/hris/{connection_id}/taxonomy" example="hris_taxonomy" -->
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

    res, err := s.Taxonomy.CreateHrisTaxonomy(ctx, operations.CreateHrisTaxonomyRequest{
        HrisTaxonomy: shared.HrisTaxonomy{
            AlternativeNames: []string{
                "Supervisor",
                "Customer",
            },
            CreatedAt: types.MustNewTimeFromString("2022-06-23T02:10:00.789Z"),
            Description: unifiedgosdk.Pointer("Ea commodo turbo."),
            Domain: unifiedgosdk.Pointer("Music"),
            ID: unifiedgosdk.Pointer("6d6374f0-aac8-4abc-98a7-c657e09c3ff4"),
            IsActive: unifiedgosdk.Pointer(false),
            Metadata: []shared.HrisMetadata{},
            Name: unifiedgosdk.Pointer("Chief Accountability Representative"),
            Subcategory: unifiedgosdk.Pointer("Granite"),
            Type: shared.HrisTaxonomyTypeKnowledge.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2023-06-12T06:43:56.488Z"),
            URL: unifiedgosdk.Pointer("https://happy-go-lucky-devastation.com"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.HrisTaxonomy != nil {
        switch res.HrisTaxonomy.Mapped.Type {
            case shared.HrisTaxonomyMappedTypeMapOfAny:
                // res.HrisTaxonomy.Mapped.MapOfAny is populated
            case shared.HrisTaxonomyMappedTypeStr:
                // res.HrisTaxonomy.Mapped.Str is populated
            case shared.HrisTaxonomyMappedTypeNumber:
                // res.HrisTaxonomy.Mapped.Number is populated
            case shared.HrisTaxonomyMappedTypeBoolean:
                // res.HrisTaxonomy.Mapped.Boolean is populated
            case shared.HrisTaxonomyMappedTypeArrayOfHrisTaxonomy5:
                // res.HrisTaxonomy.Mapped.ArrayOfHrisTaxonomy5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.CreateHrisTaxonomyRequest](../../pkg/models/operations/createhristaxonomyrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.CreateHrisTaxonomyResponse](../../pkg/models/operations/createhristaxonomyresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetHrisTaxonomy

Retrieves a single HrisTaxonomy by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getHrisTaxonomy" method="get" path="/hris/{connection_id}/taxonomy/{id}" -->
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

    res, err := s.Taxonomy.GetHrisTaxonomy(ctx, operations.GetHrisTaxonomyRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.HrisTaxonomy != nil {
        switch res.HrisTaxonomy.Mapped.Type {
            case shared.HrisTaxonomyMappedTypeMapOfAny:
                // res.HrisTaxonomy.Mapped.MapOfAny is populated
            case shared.HrisTaxonomyMappedTypeStr:
                // res.HrisTaxonomy.Mapped.Str is populated
            case shared.HrisTaxonomyMappedTypeNumber:
                // res.HrisTaxonomy.Mapped.Number is populated
            case shared.HrisTaxonomyMappedTypeBoolean:
                // res.HrisTaxonomy.Mapped.Boolean is populated
            case shared.HrisTaxonomyMappedTypeArrayOfHrisTaxonomy5:
                // res.HrisTaxonomy.Mapped.ArrayOfHrisTaxonomy5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.GetHrisTaxonomyRequest](../../pkg/models/operations/gethristaxonomyrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.GetHrisTaxonomyResponse](../../pkg/models/operations/gethristaxonomyresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListCrmTaxonomies

Returns a list of CrmTaxonomies. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listCrmTaxonomies" method="get" path="/crm/{connection_id}/taxonomy" -->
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

    res, err := s.Taxonomy.ListCrmTaxonomies(ctx, operations.ListCrmTaxonomiesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CrmTaxonomies != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.ListCrmTaxonomiesRequest](../../pkg/models/operations/listcrmtaxonomiesrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.ListCrmTaxonomiesResponse](../../pkg/models/operations/listcrmtaxonomiesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListHrisTaxonomies

Returns a list of HrisTaxonomies. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listHrisTaxonomies" method="get" path="/hris/{connection_id}/taxonomy" -->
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

    res, err := s.Taxonomy.ListHrisTaxonomies(ctx, operations.ListHrisTaxonomiesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.HrisTaxonomies != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.ListHrisTaxonomiesRequest](../../pkg/models/operations/listhristaxonomiesrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.ListHrisTaxonomiesResponse](../../pkg/models/operations/listhristaxonomiesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchHrisTaxonomy

Updates the HrisTaxonomy identified by `id`. Provide the unified HrisTaxonomy fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchHrisTaxonomy" method="patch" path="/hris/{connection_id}/taxonomy/{id}" example="hris_taxonomy" -->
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

    res, err := s.Taxonomy.PatchHrisTaxonomy(ctx, operations.PatchHrisTaxonomyRequest{
        HrisTaxonomy: shared.HrisTaxonomy{
            AlternativeNames: []string{
                "Supervisor",
                "Customer",
            },
            CreatedAt: types.MustNewTimeFromString("2022-06-23T02:10:00.789Z"),
            Description: unifiedgosdk.Pointer("Ea commodo turbo."),
            Domain: unifiedgosdk.Pointer("Music"),
            ID: unifiedgosdk.Pointer("ec2d8656-56bc-43e4-903f-7838812f6424"),
            IsActive: unifiedgosdk.Pointer(false),
            Metadata: []shared.HrisMetadata{},
            Name: unifiedgosdk.Pointer("Chief Accountability Representative"),
            Subcategory: unifiedgosdk.Pointer("Granite"),
            Type: shared.HrisTaxonomyTypeKnowledge.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2023-06-12T06:43:56.489Z"),
            URL: unifiedgosdk.Pointer("https://happy-go-lucky-devastation.com"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.HrisTaxonomy != nil {
        switch res.HrisTaxonomy.Mapped.Type {
            case shared.HrisTaxonomyMappedTypeMapOfAny:
                // res.HrisTaxonomy.Mapped.MapOfAny is populated
            case shared.HrisTaxonomyMappedTypeStr:
                // res.HrisTaxonomy.Mapped.Str is populated
            case shared.HrisTaxonomyMappedTypeNumber:
                // res.HrisTaxonomy.Mapped.Number is populated
            case shared.HrisTaxonomyMappedTypeBoolean:
                // res.HrisTaxonomy.Mapped.Boolean is populated
            case shared.HrisTaxonomyMappedTypeArrayOfHrisTaxonomy5:
                // res.HrisTaxonomy.Mapped.ArrayOfHrisTaxonomy5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.PatchHrisTaxonomyRequest](../../pkg/models/operations/patchhristaxonomyrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.PatchHrisTaxonomyResponse](../../pkg/models/operations/patchhristaxonomyresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveHrisTaxonomy

Deletes the HrisTaxonomy identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeHrisTaxonomy" method="delete" path="/hris/{connection_id}/taxonomy/{id}" -->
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

    res, err := s.Taxonomy.RemoveHrisTaxonomy(ctx, operations.RemoveHrisTaxonomyRequest{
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
| `request`                                                                                        | [operations.RemoveHrisTaxonomyRequest](../../pkg/models/operations/removehristaxonomyrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.RemoveHrisTaxonomyResponse](../../pkg/models/operations/removehristaxonomyresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateHrisTaxonomy

Updates the HrisTaxonomy identified by `id`. Provide the unified HrisTaxonomy fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateHrisTaxonomy" method="put" path="/hris/{connection_id}/taxonomy/{id}" example="hris_taxonomy" -->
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

    res, err := s.Taxonomy.UpdateHrisTaxonomy(ctx, operations.UpdateHrisTaxonomyRequest{
        HrisTaxonomy: shared.HrisTaxonomy{
            AlternativeNames: []string{
                "Supervisor",
                "Customer",
            },
            CreatedAt: types.MustNewTimeFromString("2022-06-23T02:10:00.789Z"),
            Description: unifiedgosdk.Pointer("Ea commodo turbo."),
            Domain: unifiedgosdk.Pointer("Music"),
            ID: unifiedgosdk.Pointer("ec2d8656-56bc-43e4-903f-7838812f6424"),
            IsActive: unifiedgosdk.Pointer(false),
            Metadata: []shared.HrisMetadata{},
            Name: unifiedgosdk.Pointer("Chief Accountability Representative"),
            Subcategory: unifiedgosdk.Pointer("Granite"),
            Type: shared.HrisTaxonomyTypeKnowledge.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2023-06-12T06:43:56.489Z"),
            URL: unifiedgosdk.Pointer("https://happy-go-lucky-devastation.com"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.HrisTaxonomy != nil {
        switch res.HrisTaxonomy.Mapped.Type {
            case shared.HrisTaxonomyMappedTypeMapOfAny:
                // res.HrisTaxonomy.Mapped.MapOfAny is populated
            case shared.HrisTaxonomyMappedTypeStr:
                // res.HrisTaxonomy.Mapped.Str is populated
            case shared.HrisTaxonomyMappedTypeNumber:
                // res.HrisTaxonomy.Mapped.Number is populated
            case shared.HrisTaxonomyMappedTypeBoolean:
                // res.HrisTaxonomy.Mapped.Boolean is populated
            case shared.HrisTaxonomyMappedTypeArrayOfHrisTaxonomy5:
                // res.HrisTaxonomy.Mapped.ArrayOfHrisTaxonomy5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.UpdateHrisTaxonomyRequest](../../pkg/models/operations/updatehristaxonomyrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.UpdateHrisTaxonomyResponse](../../pkg/models/operations/updatehristaxonomyresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |