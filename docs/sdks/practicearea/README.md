# Practicearea

## Overview

### Available Operations

* [CreateLegalPracticearea](#createlegalpracticearea) - Create a practicearea
* [GetLegalPracticearea](#getlegalpracticearea) - Retrieve a practicearea
* [ListLegalPracticeareas](#listlegalpracticeareas) - List all practiceareas
* [PatchLegalPracticearea](#patchlegalpracticearea) - Update a practicearea
* [RemoveLegalPracticearea](#removelegalpracticearea) - Remove a practicearea
* [UpdateLegalPracticearea](#updatelegalpracticearea) - Update a practicearea

## CreateLegalPracticearea

Creates a LegalPracticearea. Provide the unified LegalPracticearea fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created LegalPracticearea.

### Example Usage

<!-- UsageSnippet language="go" operationID="createLegalPracticearea" method="post" path="/legal/{connection_id}/practicearea" example="legal_practicearea" -->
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

    res, err := s.Practicearea.CreateLegalPracticearea(ctx, operations.CreateLegalPracticeareaRequest{
        LegalPracticearea: shared.LegalPracticearea{
            Code: unifiedgosdk.Pointer("TLV"),
            CreatedAt: types.MustNewTimeFromString("2023-01-28T21:00:26.264Z"),
            ID: unifiedgosdk.Pointer("625371a7-90bc-4727-a64c-946028685328"),
            Metadata: []shared.LegalMetadata{},
            Name: unifiedgosdk.Pointer("advanced Law"),
            Type: shared.LegalPracticeareaTypeEducation.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2025-10-11T15:17:55.718Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.LegalPracticearea != nil {
        switch res.LegalPracticearea.Mapped.Type {
            case shared.LegalPracticeareaMappedTypeMapOfAny:
                // res.LegalPracticearea.Mapped.MapOfAny is populated
            case shared.LegalPracticeareaMappedTypeStr:
                // res.LegalPracticearea.Mapped.Str is populated
            case shared.LegalPracticeareaMappedTypeNumber:
                // res.LegalPracticearea.Mapped.Number is populated
            case shared.LegalPracticeareaMappedTypeBoolean:
                // res.LegalPracticearea.Mapped.Boolean is populated
            case shared.LegalPracticeareaMappedTypeArrayOfLegalPracticearea5:
                // res.LegalPracticearea.Mapped.ArrayOfLegalPracticearea5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                      | :heavy_check_mark:                                                                                         | The context to use for the request.                                                                        |
| `request`                                                                                                  | [operations.CreateLegalPracticeareaRequest](../../pkg/models/operations/createlegalpracticearearequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.CreateLegalPracticeareaResponse](../../pkg/models/operations/createlegalpracticearearesponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetLegalPracticearea

Retrieves a single LegalPracticearea by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getLegalPracticearea" method="get" path="/legal/{connection_id}/practicearea/{id}" -->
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

    res, err := s.Practicearea.GetLegalPracticearea(ctx, operations.GetLegalPracticeareaRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.LegalPracticearea != nil {
        switch res.LegalPracticearea.Mapped.Type {
            case shared.LegalPracticeareaMappedTypeMapOfAny:
                // res.LegalPracticearea.Mapped.MapOfAny is populated
            case shared.LegalPracticeareaMappedTypeStr:
                // res.LegalPracticearea.Mapped.Str is populated
            case shared.LegalPracticeareaMappedTypeNumber:
                // res.LegalPracticearea.Mapped.Number is populated
            case shared.LegalPracticeareaMappedTypeBoolean:
                // res.LegalPracticearea.Mapped.Boolean is populated
            case shared.LegalPracticeareaMappedTypeArrayOfLegalPracticearea5:
                // res.LegalPracticearea.Mapped.ArrayOfLegalPracticearea5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.GetLegalPracticeareaRequest](../../pkg/models/operations/getlegalpracticearearequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.GetLegalPracticeareaResponse](../../pkg/models/operations/getlegalpracticearearesponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListLegalPracticeareas

Returns a list of LegalPracticeareas. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listLegalPracticeareas" method="get" path="/legal/{connection_id}/practicearea" -->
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

    res, err := s.Practicearea.ListLegalPracticeareas(ctx, operations.ListLegalPracticeareasRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.LegalPracticeareas != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.ListLegalPracticeareasRequest](../../pkg/models/operations/listlegalpracticeareasrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.ListLegalPracticeareasResponse](../../pkg/models/operations/listlegalpracticeareasresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchLegalPracticearea

Updates the LegalPracticearea identified by `id`. Provide the unified LegalPracticearea fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchLegalPracticearea" method="patch" path="/legal/{connection_id}/practicearea/{id}" example="legal_practicearea" -->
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

    res, err := s.Practicearea.PatchLegalPracticearea(ctx, operations.PatchLegalPracticeareaRequest{
        LegalPracticearea: shared.LegalPracticearea{
            Code: unifiedgosdk.Pointer("TLV"),
            CreatedAt: types.MustNewTimeFromString("2023-01-28T21:00:26.264Z"),
            ID: unifiedgosdk.Pointer("df66882d-3e95-4c2f-9d12-dea0e9eb490d"),
            Metadata: []shared.LegalMetadata{},
            Name: unifiedgosdk.Pointer("advanced Law"),
            Type: shared.LegalPracticeareaTypeEducation.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2025-10-11T15:17:55.722Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.LegalPracticearea != nil {
        switch res.LegalPracticearea.Mapped.Type {
            case shared.LegalPracticeareaMappedTypeMapOfAny:
                // res.LegalPracticearea.Mapped.MapOfAny is populated
            case shared.LegalPracticeareaMappedTypeStr:
                // res.LegalPracticearea.Mapped.Str is populated
            case shared.LegalPracticeareaMappedTypeNumber:
                // res.LegalPracticearea.Mapped.Number is populated
            case shared.LegalPracticeareaMappedTypeBoolean:
                // res.LegalPracticearea.Mapped.Boolean is populated
            case shared.LegalPracticeareaMappedTypeArrayOfLegalPracticearea5:
                // res.LegalPracticearea.Mapped.ArrayOfLegalPracticearea5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.PatchLegalPracticeareaRequest](../../pkg/models/operations/patchlegalpracticearearequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.PatchLegalPracticeareaResponse](../../pkg/models/operations/patchlegalpracticearearesponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveLegalPracticearea

Deletes the LegalPracticearea identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeLegalPracticearea" method="delete" path="/legal/{connection_id}/practicearea/{id}" -->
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

    res, err := s.Practicearea.RemoveLegalPracticearea(ctx, operations.RemoveLegalPracticeareaRequest{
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
| `request`                                                                                                  | [operations.RemoveLegalPracticeareaRequest](../../pkg/models/operations/removelegalpracticearearequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.RemoveLegalPracticeareaResponse](../../pkg/models/operations/removelegalpracticearearesponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateLegalPracticearea

Updates the LegalPracticearea identified by `id`. Provide the unified LegalPracticearea fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateLegalPracticearea" method="put" path="/legal/{connection_id}/practicearea/{id}" example="legal_practicearea" -->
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

    res, err := s.Practicearea.UpdateLegalPracticearea(ctx, operations.UpdateLegalPracticeareaRequest{
        LegalPracticearea: shared.LegalPracticearea{
            Code: unifiedgosdk.Pointer("TLV"),
            CreatedAt: types.MustNewTimeFromString("2023-01-28T21:00:26.264Z"),
            ID: unifiedgosdk.Pointer("df66882d-3e95-4c2f-9d12-dea0e9eb490d"),
            Metadata: []shared.LegalMetadata{},
            Name: unifiedgosdk.Pointer("advanced Law"),
            Type: shared.LegalPracticeareaTypeEducation.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2025-10-11T15:17:55.722Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.LegalPracticearea != nil {
        switch res.LegalPracticearea.Mapped.Type {
            case shared.LegalPracticeareaMappedTypeMapOfAny:
                // res.LegalPracticearea.Mapped.MapOfAny is populated
            case shared.LegalPracticeareaMappedTypeStr:
                // res.LegalPracticearea.Mapped.Str is populated
            case shared.LegalPracticeareaMappedTypeNumber:
                // res.LegalPracticearea.Mapped.Number is populated
            case shared.LegalPracticeareaMappedTypeBoolean:
                // res.LegalPracticearea.Mapped.Boolean is populated
            case shared.LegalPracticeareaMappedTypeArrayOfLegalPracticearea5:
                // res.LegalPracticearea.Mapped.ArrayOfLegalPracticearea5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                      | :heavy_check_mark:                                                                                         | The context to use for the request.                                                                        |
| `request`                                                                                                  | [operations.UpdateLegalPracticeareaRequest](../../pkg/models/operations/updatelegalpracticearearequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.UpdateLegalPracticeareaResponse](../../pkg/models/operations/updatelegalpracticearearesponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |