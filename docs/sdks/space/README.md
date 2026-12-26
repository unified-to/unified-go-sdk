# Space

## Overview

### Available Operations

* [CreateKmsSpace](#createkmsspace) - Create a space
* [GetKmsSpace](#getkmsspace) - Retrieve a space
* [ListKmsSpaces](#listkmsspaces) - List all spaces
* [PatchKmsSpace](#patchkmsspace) - Update a space
* [RemoveKmsSpace](#removekmsspace) - Remove a space
* [UpdateKmsSpace](#updatekmsspace) - Update a space

## CreateKmsSpace

Creates a KmsSpace. Provide the unified KmsSpace fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created KmsSpace.

### Example Usage

<!-- UsageSnippet language="go" operationID="createKmsSpace" method="post" path="/kms/{connection_id}/space" example="kms_space" -->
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

    res, err := s.Space.CreateKmsSpace(ctx, operations.CreateKmsSpaceRequest{
        KmsSpace: shared.KmsSpace{
            CreatedAt: types.MustNewTimeFromString("2022-10-31T00:56:54.246Z"),
            Description: unifiedgosdk.Pointer("Ante statua defluo virga autem."),
            ID: unifiedgosdk.Pointer("ad69d733-6042-4aea-ad26-b9c6857a0ca9"),
            IsActive: unifiedgosdk.Pointer(false),
            Metadata: []shared.KmsPageMetadata{},
            Name: unifiedgosdk.Pointer("remark"),
            UpdatedAt: types.MustNewTimeFromString("2026-02-20T10:29:42.766Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.KmsSpace != nil {
        switch res.KmsSpace.Mapped.Type {
            case shared.KmsSpaceMappedTypeMapOfAny:
                // res.KmsSpace.Mapped.MapOfAny is populated
            case shared.KmsSpaceMappedTypeStr:
                // res.KmsSpace.Mapped.Str is populated
            case shared.KmsSpaceMappedTypeNumber:
                // res.KmsSpace.Mapped.Number is populated
            case shared.KmsSpaceMappedTypeBoolean:
                // res.KmsSpace.Mapped.Boolean is populated
            case shared.KmsSpaceMappedTypeArrayOfKmsSpace5:
                // res.KmsSpace.Mapped.ArrayOfKmsSpace5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.CreateKmsSpaceRequest](../../pkg/models/operations/createkmsspacerequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.CreateKmsSpaceResponse](../../pkg/models/operations/createkmsspaceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetKmsSpace

Retrieves a single KmsSpace by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getKmsSpace" method="get" path="/kms/{connection_id}/space/{id}" -->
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

    res, err := s.Space.GetKmsSpace(ctx, operations.GetKmsSpaceRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.KmsSpace != nil {
        switch res.KmsSpace.Mapped.Type {
            case shared.KmsSpaceMappedTypeMapOfAny:
                // res.KmsSpace.Mapped.MapOfAny is populated
            case shared.KmsSpaceMappedTypeStr:
                // res.KmsSpace.Mapped.Str is populated
            case shared.KmsSpaceMappedTypeNumber:
                // res.KmsSpace.Mapped.Number is populated
            case shared.KmsSpaceMappedTypeBoolean:
                // res.KmsSpace.Mapped.Boolean is populated
            case shared.KmsSpaceMappedTypeArrayOfKmsSpace5:
                // res.KmsSpace.Mapped.ArrayOfKmsSpace5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `ctx`                                                                              | [context.Context](https://pkg.go.dev/context#Context)                              | :heavy_check_mark:                                                                 | The context to use for the request.                                                |
| `request`                                                                          | [operations.GetKmsSpaceRequest](../../pkg/models/operations/getkmsspacerequest.md) | :heavy_check_mark:                                                                 | The request object to use for the request.                                         |
| `opts`                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                       | :heavy_minus_sign:                                                                 | The options for this request.                                                      |

### Response

**[*operations.GetKmsSpaceResponse](../../pkg/models/operations/getkmsspaceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListKmsSpaces

Returns a list of KmsSpaces. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listKmsSpaces" method="get" path="/kms/{connection_id}/space" -->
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

    res, err := s.Space.ListKmsSpaces(ctx, operations.ListKmsSpacesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.KmsSpaces != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `ctx`                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                  | :heavy_check_mark:                                                                     | The context to use for the request.                                                    |
| `request`                                                                              | [operations.ListKmsSpacesRequest](../../pkg/models/operations/listkmsspacesrequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `opts`                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                           | :heavy_minus_sign:                                                                     | The options for this request.                                                          |

### Response

**[*operations.ListKmsSpacesResponse](../../pkg/models/operations/listkmsspacesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchKmsSpace

Updates the KmsSpace identified by `id`. Provide the unified KmsSpace fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchKmsSpace" method="patch" path="/kms/{connection_id}/space/{id}" example="kms_space" -->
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

    res, err := s.Space.PatchKmsSpace(ctx, operations.PatchKmsSpaceRequest{
        KmsSpace: shared.KmsSpace{
            CreatedAt: types.MustNewTimeFromString("2022-10-31T00:56:54.246Z"),
            Description: unifiedgosdk.Pointer("Ante statua defluo virga autem."),
            ID: unifiedgosdk.Pointer("010bf2f7-9ddd-4eef-952a-b859af107422"),
            IsActive: unifiedgosdk.Pointer(false),
            Metadata: []shared.KmsPageMetadata{},
            Name: unifiedgosdk.Pointer("remark"),
            UpdatedAt: types.MustNewTimeFromString("2026-02-20T10:29:42.770Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.KmsSpace != nil {
        switch res.KmsSpace.Mapped.Type {
            case shared.KmsSpaceMappedTypeMapOfAny:
                // res.KmsSpace.Mapped.MapOfAny is populated
            case shared.KmsSpaceMappedTypeStr:
                // res.KmsSpace.Mapped.Str is populated
            case shared.KmsSpaceMappedTypeNumber:
                // res.KmsSpace.Mapped.Number is populated
            case shared.KmsSpaceMappedTypeBoolean:
                // res.KmsSpace.Mapped.Boolean is populated
            case shared.KmsSpaceMappedTypeArrayOfKmsSpace5:
                // res.KmsSpace.Mapped.ArrayOfKmsSpace5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `ctx`                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                  | :heavy_check_mark:                                                                     | The context to use for the request.                                                    |
| `request`                                                                              | [operations.PatchKmsSpaceRequest](../../pkg/models/operations/patchkmsspacerequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `opts`                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                           | :heavy_minus_sign:                                                                     | The options for this request.                                                          |

### Response

**[*operations.PatchKmsSpaceResponse](../../pkg/models/operations/patchkmsspaceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveKmsSpace

Deletes the KmsSpace identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeKmsSpace" method="delete" path="/kms/{connection_id}/space/{id}" -->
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

    res, err := s.Space.RemoveKmsSpace(ctx, operations.RemoveKmsSpaceRequest{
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

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.RemoveKmsSpaceRequest](../../pkg/models/operations/removekmsspacerequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.RemoveKmsSpaceResponse](../../pkg/models/operations/removekmsspaceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateKmsSpace

Updates the KmsSpace identified by `id`. Provide the unified KmsSpace fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateKmsSpace" method="put" path="/kms/{connection_id}/space/{id}" example="kms_space" -->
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

    res, err := s.Space.UpdateKmsSpace(ctx, operations.UpdateKmsSpaceRequest{
        KmsSpace: shared.KmsSpace{
            CreatedAt: types.MustNewTimeFromString("2022-10-31T00:56:54.246Z"),
            Description: unifiedgosdk.Pointer("Ante statua defluo virga autem."),
            ID: unifiedgosdk.Pointer("010bf2f7-9ddd-4eef-952a-b859af107422"),
            IsActive: unifiedgosdk.Pointer(false),
            Metadata: []shared.KmsPageMetadata{},
            Name: unifiedgosdk.Pointer("remark"),
            UpdatedAt: types.MustNewTimeFromString("2026-02-20T10:29:42.770Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.KmsSpace != nil {
        switch res.KmsSpace.Mapped.Type {
            case shared.KmsSpaceMappedTypeMapOfAny:
                // res.KmsSpace.Mapped.MapOfAny is populated
            case shared.KmsSpaceMappedTypeStr:
                // res.KmsSpace.Mapped.Str is populated
            case shared.KmsSpaceMappedTypeNumber:
                // res.KmsSpace.Mapped.Number is populated
            case shared.KmsSpaceMappedTypeBoolean:
                // res.KmsSpace.Mapped.Boolean is populated
            case shared.KmsSpaceMappedTypeArrayOfKmsSpace5:
                // res.KmsSpace.Mapped.ArrayOfKmsSpace5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.UpdateKmsSpaceRequest](../../pkg/models/operations/updatekmsspacerequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.UpdateKmsSpaceResponse](../../pkg/models/operations/updatekmsspaceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |