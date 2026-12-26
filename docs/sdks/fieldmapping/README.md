# Fieldmapping

## Overview

### Available Operations

* [CreateUnifiedFieldmapping](#createunifiedfieldmapping) - Create field mappings for an integration and object
* [GetUnifiedFieldmapping](#getunifiedfieldmapping) - Retrieve field mappings
* [ListUnifiedFieldmappings](#listunifiedfieldmappings) - List field mappings
* [PatchUnifiedFieldmapping](#patchunifiedfieldmapping) - Update field mappings
* [RemoveUnifiedFieldmapping](#removeunifiedfieldmapping) - Remove field mappings
* [UpdateUnifiedFieldmapping](#updateunifiedfieldmapping) - Update field mappings

## CreateUnifiedFieldmapping

Create field mappings for an integration and object

### Example Usage

<!-- UsageSnippet language="go" operationID="createUnifiedFieldmapping" method="post" path="/unified/fieldmapping" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Fieldmapping.CreateUnifiedFieldmapping(ctx, shared.Fieldmapping{
        IntegrationType: "<value>",
        Mappings: []shared.FieldmappingMapping{
            shared.FieldmappingMapping{
                Name: "<value>",
                Source: "<value>",
            },
        },
        ObjectType: shared.FieldmappingObjectTypeHrisEmployee,
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.Fieldmapping != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                      | Type                                                           | Required                                                       | Description                                                    |
| -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- |
| `ctx`                                                          | [context.Context](https://pkg.go.dev/context#Context)          | :heavy_check_mark:                                             | The context to use for the request.                            |
| `request`                                                      | [shared.Fieldmapping](../../pkg/models/shared/fieldmapping.md) | :heavy_check_mark:                                             | The request object to use for the request.                     |
| `opts`                                                         | [][operations.Option](../../pkg/models/operations/option.md)   | :heavy_minus_sign:                                             | The options for this request.                                  |

### Response

**[*operations.CreateUnifiedFieldmappingResponse](../../pkg/models/operations/createunifiedfieldmappingresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetUnifiedFieldmapping

Retrieve field mappings

### Example Usage

<!-- UsageSnippet language="go" operationID="getUnifiedFieldmapping" method="get" path="/unified/fieldmapping/{id}" -->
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

    res, err := s.Fieldmapping.GetUnifiedFieldmapping(ctx, operations.GetUnifiedFieldmappingRequest{
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.Fieldmapping != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.GetUnifiedFieldmappingRequest](../../pkg/models/operations/getunifiedfieldmappingrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.GetUnifiedFieldmappingResponse](../../pkg/models/operations/getunifiedfieldmappingresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListUnifiedFieldmappings

List field mappings

### Example Usage

<!-- UsageSnippet language="go" operationID="listUnifiedFieldmappings" method="get" path="/unified/fieldmapping" -->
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

    res, err := s.Fieldmapping.ListUnifiedFieldmappings(ctx, operations.ListUnifiedFieldmappingsRequest{})
    if err != nil {
        log.Fatal(err)
    }
    if res.Fieldmappings != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                    | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                                        | :heavy_check_mark:                                                                                           | The context to use for the request.                                                                          |
| `request`                                                                                                    | [operations.ListUnifiedFieldmappingsRequest](../../pkg/models/operations/listunifiedfieldmappingsrequest.md) | :heavy_check_mark:                                                                                           | The request object to use for the request.                                                                   |
| `opts`                                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                                 | :heavy_minus_sign:                                                                                           | The options for this request.                                                                                |

### Response

**[*operations.ListUnifiedFieldmappingsResponse](../../pkg/models/operations/listunifiedfieldmappingsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchUnifiedFieldmapping

Update field mappings

### Example Usage

<!-- UsageSnippet language="go" operationID="patchUnifiedFieldmapping" method="patch" path="/unified/fieldmapping/{id}" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Fieldmapping.PatchUnifiedFieldmapping(ctx, operations.PatchUnifiedFieldmappingRequest{
        Fieldmapping: shared.Fieldmapping{
            IntegrationType: "<value>",
            Mappings: []shared.FieldmappingMapping{},
            ObjectType: shared.FieldmappingObjectTypeFormsForm,
        },
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.Fieldmapping != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                    | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                                        | :heavy_check_mark:                                                                                           | The context to use for the request.                                                                          |
| `request`                                                                                                    | [operations.PatchUnifiedFieldmappingRequest](../../pkg/models/operations/patchunifiedfieldmappingrequest.md) | :heavy_check_mark:                                                                                           | The request object to use for the request.                                                                   |
| `opts`                                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                                 | :heavy_minus_sign:                                                                                           | The options for this request.                                                                                |

### Response

**[*operations.PatchUnifiedFieldmappingResponse](../../pkg/models/operations/patchunifiedfieldmappingresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveUnifiedFieldmapping

Remove field mappings

### Example Usage

<!-- UsageSnippet language="go" operationID="removeUnifiedFieldmapping" method="delete" path="/unified/fieldmapping/{id}" -->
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

    res, err := s.Fieldmapping.RemoveUnifiedFieldmapping(ctx, operations.RemoveUnifiedFieldmappingRequest{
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

| Parameter                                                                                                      | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                                          | :heavy_check_mark:                                                                                             | The context to use for the request.                                                                            |
| `request`                                                                                                      | [operations.RemoveUnifiedFieldmappingRequest](../../pkg/models/operations/removeunifiedfieldmappingrequest.md) | :heavy_check_mark:                                                                                             | The request object to use for the request.                                                                     |
| `opts`                                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                                   | :heavy_minus_sign:                                                                                             | The options for this request.                                                                                  |

### Response

**[*operations.RemoveUnifiedFieldmappingResponse](../../pkg/models/operations/removeunifiedfieldmappingresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateUnifiedFieldmapping

Update field mappings

### Example Usage

<!-- UsageSnippet language="go" operationID="updateUnifiedFieldmapping" method="put" path="/unified/fieldmapping/{id}" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Fieldmapping.UpdateUnifiedFieldmapping(ctx, operations.UpdateUnifiedFieldmappingRequest{
        Fieldmapping: shared.Fieldmapping{
            IntegrationType: "<value>",
            Mappings: []shared.FieldmappingMapping{},
            ObjectType: shared.FieldmappingObjectTypeGenaiEmbedding,
        },
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.Fieldmapping != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                      | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                                          | :heavy_check_mark:                                                                                             | The context to use for the request.                                                                            |
| `request`                                                                                                      | [operations.UpdateUnifiedFieldmappingRequest](../../pkg/models/operations/updateunifiedfieldmappingrequest.md) | :heavy_check_mark:                                                                                             | The request object to use for the request.                                                                     |
| `opts`                                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                                   | :heavy_minus_sign:                                                                                             | The options for this request.                                                                                  |

### Response

**[*operations.UpdateUnifiedFieldmappingResponse](../../pkg/models/operations/updateunifiedfieldmappingresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |