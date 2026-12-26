# Commit

## Overview

### Available Operations

* [CreateRepoCommit](#createrepocommit) - Create a commit
* [GetRepoCommit](#getrepocommit) - Retrieve a commit
* [ListRepoCommits](#listrepocommits) - List all commits
* [PatchRepoCommit](#patchrepocommit) - Update a commit
* [RemoveRepoCommit](#removerepocommit) - Remove a commit
* [UpdateRepoCommit](#updaterepocommit) - Update a commit

## CreateRepoCommit

Creates a RepoCommit. Provide the unified RepoCommit fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created RepoCommit.

### Example Usage

<!-- UsageSnippet language="go" operationID="createRepoCommit" method="post" path="/repo/{connection_id}/commit" example="repo_commit" -->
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

    res, err := s.Commit.CreateRepoCommit(ctx, operations.CreateRepoCommitRequest{
        RepoCommit: shared.RepoCommit{
            CreatedAt: types.MustNewTimeFromString("2020-07-12T16:20:42.520Z"),
            ID: unifiedgosdk.Pointer("5b9d66b2-3009-47eb-ab21-ca8f42f42b9d"),
            LinesAdded: unifiedgosdk.Pointer[float64](313.0),
            LinesChanged: unifiedgosdk.Pointer[float64](659.0),
            LinesDeleted: unifiedgosdk.Pointer[float64](482.0),
            Message: unifiedgosdk.Pointer("input bluetooth circuit"),
            Metadata: []shared.RepoMetadata{},
            RepoID: "<id>",
            UpdatedAt: types.MustNewTimeFromString("2023-06-30T13:12:38.511Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.RepoCommit != nil {
        switch res.RepoCommit.Mapped.Type {
            case shared.RepoCommitMappedTypeMapOfAny:
                // res.RepoCommit.Mapped.MapOfAny is populated
            case shared.RepoCommitMappedTypeStr:
                // res.RepoCommit.Mapped.Str is populated
            case shared.RepoCommitMappedTypeNumber:
                // res.RepoCommit.Mapped.Number is populated
            case shared.RepoCommitMappedTypeBoolean:
                // res.RepoCommit.Mapped.Boolean is populated
            case shared.RepoCommitMappedTypeArrayOfRepoCommit5:
                // res.RepoCommit.Mapped.ArrayOfRepoCommit5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.CreateRepoCommitRequest](../../pkg/models/operations/createrepocommitrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.CreateRepoCommitResponse](../../pkg/models/operations/createrepocommitresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetRepoCommit

Retrieves a single RepoCommit by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getRepoCommit" method="get" path="/repo/{connection_id}/commit/{id}" -->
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

    res, err := s.Commit.GetRepoCommit(ctx, operations.GetRepoCommitRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.RepoCommit != nil {
        switch res.RepoCommit.Mapped.Type {
            case shared.RepoCommitMappedTypeMapOfAny:
                // res.RepoCommit.Mapped.MapOfAny is populated
            case shared.RepoCommitMappedTypeStr:
                // res.RepoCommit.Mapped.Str is populated
            case shared.RepoCommitMappedTypeNumber:
                // res.RepoCommit.Mapped.Number is populated
            case shared.RepoCommitMappedTypeBoolean:
                // res.RepoCommit.Mapped.Boolean is populated
            case shared.RepoCommitMappedTypeArrayOfRepoCommit5:
                // res.RepoCommit.Mapped.ArrayOfRepoCommit5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `ctx`                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                  | :heavy_check_mark:                                                                     | The context to use for the request.                                                    |
| `request`                                                                              | [operations.GetRepoCommitRequest](../../pkg/models/operations/getrepocommitrequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `opts`                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                           | :heavy_minus_sign:                                                                     | The options for this request.                                                          |

### Response

**[*operations.GetRepoCommitResponse](../../pkg/models/operations/getrepocommitresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListRepoCommits

Returns a list of RepoCommits. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listRepoCommits" method="get" path="/repo/{connection_id}/commit" -->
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

    res, err := s.Commit.ListRepoCommits(ctx, operations.ListRepoCommitsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.RepoCommits != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.ListRepoCommitsRequest](../../pkg/models/operations/listrepocommitsrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.ListRepoCommitsResponse](../../pkg/models/operations/listrepocommitsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchRepoCommit

Updates the RepoCommit identified by `id`. Provide the unified RepoCommit fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchRepoCommit" method="patch" path="/repo/{connection_id}/commit/{id}" example="repo_commit" -->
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

    res, err := s.Commit.PatchRepoCommit(ctx, operations.PatchRepoCommitRequest{
        RepoCommit: shared.RepoCommit{
            CreatedAt: types.MustNewTimeFromString("2020-07-12T16:20:42.520Z"),
            ID: unifiedgosdk.Pointer("6acd80d3-5104-4740-b2e0-492d3ded5b12"),
            LinesAdded: unifiedgosdk.Pointer[float64](313.0),
            LinesChanged: unifiedgosdk.Pointer[float64](659.0),
            LinesDeleted: unifiedgosdk.Pointer[float64](482.0),
            Message: unifiedgosdk.Pointer("input bluetooth circuit"),
            Metadata: []shared.RepoMetadata{},
            RepoID: "<id>",
            UpdatedAt: types.MustNewTimeFromString("2023-06-30T13:12:38.513Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.RepoCommit != nil {
        switch res.RepoCommit.Mapped.Type {
            case shared.RepoCommitMappedTypeMapOfAny:
                // res.RepoCommit.Mapped.MapOfAny is populated
            case shared.RepoCommitMappedTypeStr:
                // res.RepoCommit.Mapped.Str is populated
            case shared.RepoCommitMappedTypeNumber:
                // res.RepoCommit.Mapped.Number is populated
            case shared.RepoCommitMappedTypeBoolean:
                // res.RepoCommit.Mapped.Boolean is populated
            case shared.RepoCommitMappedTypeArrayOfRepoCommit5:
                // res.RepoCommit.Mapped.ArrayOfRepoCommit5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.PatchRepoCommitRequest](../../pkg/models/operations/patchrepocommitrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.PatchRepoCommitResponse](../../pkg/models/operations/patchrepocommitresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveRepoCommit

Deletes the RepoCommit identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeRepoCommit" method="delete" path="/repo/{connection_id}/commit/{id}" -->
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

    res, err := s.Commit.RemoveRepoCommit(ctx, operations.RemoveRepoCommitRequest{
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

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.RemoveRepoCommitRequest](../../pkg/models/operations/removerepocommitrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.RemoveRepoCommitResponse](../../pkg/models/operations/removerepocommitresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateRepoCommit

Updates the RepoCommit identified by `id`. Provide the unified RepoCommit fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateRepoCommit" method="put" path="/repo/{connection_id}/commit/{id}" example="repo_commit" -->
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

    res, err := s.Commit.UpdateRepoCommit(ctx, operations.UpdateRepoCommitRequest{
        RepoCommit: shared.RepoCommit{
            CreatedAt: types.MustNewTimeFromString("2020-07-12T16:20:42.520Z"),
            ID: unifiedgosdk.Pointer("6acd80d3-5104-4740-b2e0-492d3ded5b12"),
            LinesAdded: unifiedgosdk.Pointer[float64](313.0),
            LinesChanged: unifiedgosdk.Pointer[float64](659.0),
            LinesDeleted: unifiedgosdk.Pointer[float64](482.0),
            Message: unifiedgosdk.Pointer("input bluetooth circuit"),
            Metadata: []shared.RepoMetadata{},
            RepoID: "<id>",
            UpdatedAt: types.MustNewTimeFromString("2023-06-30T13:12:38.513Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.RepoCommit != nil {
        switch res.RepoCommit.Mapped.Type {
            case shared.RepoCommitMappedTypeMapOfAny:
                // res.RepoCommit.Mapped.MapOfAny is populated
            case shared.RepoCommitMappedTypeStr:
                // res.RepoCommit.Mapped.Str is populated
            case shared.RepoCommitMappedTypeNumber:
                // res.RepoCommit.Mapped.Number is populated
            case shared.RepoCommitMappedTypeBoolean:
                // res.RepoCommit.Mapped.Boolean is populated
            case shared.RepoCommitMappedTypeArrayOfRepoCommit5:
                // res.RepoCommit.Mapped.ArrayOfRepoCommit5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.UpdateRepoCommitRequest](../../pkg/models/operations/updaterepocommitrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.UpdateRepoCommitResponse](../../pkg/models/operations/updaterepocommitresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |