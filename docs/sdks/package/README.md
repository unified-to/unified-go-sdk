# Package

## Overview

### Available Operations

* [CreateAssessmentPackage](#createassessmentpackage) - Create an assessment package
* [GetAssessmentPackage](#getassessmentpackage) - Get an assessment package
* [GetVerificationPackage](#getverificationpackage) - Retrieve a package
* [ListAssessmentPackages](#listassessmentpackages) - List assessment packages
* [ListVerificationPackages](#listverificationpackages) - List all packages
* [PatchAssessmentPackage](#patchassessmentpackage) - Update an assessment package
* [RemoveAssessmentPackage](#removeassessmentpackage) - Delete an assessment package
* [UpdateAssessmentPackage](#updateassessmentpackage) - Update an assessment package

## CreateAssessmentPackage

Create an assessment package

### Example Usage

<!-- UsageSnippet language="go" operationID="createAssessmentPackage" method="post" path="/assessment/{connection_id}/package" example="assessment_package" -->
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

    res, err := s.Package.CreateAssessmentPackage(ctx, operations.CreateAssessmentPackageRequest{
        AssessmentPackage: shared.AssessmentPackage{
            Aliases: []string{
                "ancilla",
            },
            CreatedAt: types.MustNewTimeFromString("2022-11-18T19:48:39.433Z"),
            Description: unifiedgosdk.Pointer("Urbs tergiversatio admitto summa accusator."),
            HasRedirectURL: unifiedgosdk.Pointer(true),
            HasTargetURL: unifiedgosdk.Pointer(false),
            ID: unifiedgosdk.Pointer("ab77f508-b280-44ba-9ccb-d5dab888a4e5"),
            InfoURL: unifiedgosdk.Pointer("https://unkempt-habit.net"),
            IntegrationTypes: []string{
                "tabesco",
            },
            MaxScore: unifiedgosdk.Pointer[float64](22.0),
            Metadata: []shared.AssessmentMetadata{},
            Name: unifiedgosdk.Pointer("Doloremque vigor surgo tabella cupiditas abduco clarus clamo consectetur averto."),
            NeedsIPAddress: unifiedgosdk.Pointer(true),
            Parameters: []shared.AssessmentParameter{},
            Regions: []shared.AssessmentPackageRegion{},
            Tags: []string{
                "eos",
            },
            Type: shared.AssessmentPackageTypeVideoInterview,
            UpdatedAt: types.MustNewTimeFromString("2023-10-09T16:06:15.729Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AssessmentPackage != nil {
        switch res.AssessmentPackage.Mapped.Type {
            case shared.AssessmentPackageMappedTypeMapOfAny:
                // res.AssessmentPackage.Mapped.MapOfAny is populated
            case shared.AssessmentPackageMappedTypeStr:
                // res.AssessmentPackage.Mapped.Str is populated
            case shared.AssessmentPackageMappedTypeNumber:
                // res.AssessmentPackage.Mapped.Number is populated
            case shared.AssessmentPackageMappedTypeBoolean:
                // res.AssessmentPackage.Mapped.Boolean is populated
            case shared.AssessmentPackageMappedTypeArrayOfAssessmentPackage5:
                // res.AssessmentPackage.Mapped.ArrayOfAssessmentPackage5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                      | :heavy_check_mark:                                                                                         | The context to use for the request.                                                                        |
| `request`                                                                                                  | [operations.CreateAssessmentPackageRequest](../../pkg/models/operations/createassessmentpackagerequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.CreateAssessmentPackageResponse](../../pkg/models/operations/createassessmentpackageresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetAssessmentPackage

Get an assessment package

### Example Usage

<!-- UsageSnippet language="go" operationID="getAssessmentPackage" method="get" path="/assessment/{connection_id}/package/{id}" -->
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

    res, err := s.Package.GetAssessmentPackage(ctx, operations.GetAssessmentPackageRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AssessmentPackage != nil {
        switch res.AssessmentPackage.Mapped.Type {
            case shared.AssessmentPackageMappedTypeMapOfAny:
                // res.AssessmentPackage.Mapped.MapOfAny is populated
            case shared.AssessmentPackageMappedTypeStr:
                // res.AssessmentPackage.Mapped.Str is populated
            case shared.AssessmentPackageMappedTypeNumber:
                // res.AssessmentPackage.Mapped.Number is populated
            case shared.AssessmentPackageMappedTypeBoolean:
                // res.AssessmentPackage.Mapped.Boolean is populated
            case shared.AssessmentPackageMappedTypeArrayOfAssessmentPackage5:
                // res.AssessmentPackage.Mapped.ArrayOfAssessmentPackage5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.GetAssessmentPackageRequest](../../pkg/models/operations/getassessmentpackagerequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.GetAssessmentPackageResponse](../../pkg/models/operations/getassessmentpackageresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetVerificationPackage

Retrieves a single VerificationPackage by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getVerificationPackage" method="get" path="/verification/{connection_id}/package/{id}" -->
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

    res, err := s.Package.GetVerificationPackage(ctx, operations.GetVerificationPackageRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.VerificationPackage != nil {
        switch res.VerificationPackage.Mapped.Type {
            case shared.VerificationPackageMappedTypeMapOfAny:
                // res.VerificationPackage.Mapped.MapOfAny is populated
            case shared.VerificationPackageMappedTypeStr:
                // res.VerificationPackage.Mapped.Str is populated
            case shared.VerificationPackageMappedTypeNumber:
                // res.VerificationPackage.Mapped.Number is populated
            case shared.VerificationPackageMappedTypeBoolean:
                // res.VerificationPackage.Mapped.Boolean is populated
            case shared.VerificationPackageMappedTypeArrayOfVerificationPackage5:
                // res.VerificationPackage.Mapped.ArrayOfVerificationPackage5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.GetVerificationPackageRequest](../../pkg/models/operations/getverificationpackagerequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.GetVerificationPackageResponse](../../pkg/models/operations/getverificationpackageresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListAssessmentPackages

List assessment packages

### Example Usage

<!-- UsageSnippet language="go" operationID="listAssessmentPackages" method="get" path="/assessment/{connection_id}/package" -->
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

    res, err := s.Package.ListAssessmentPackages(ctx, operations.ListAssessmentPackagesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AssessmentPackages != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.ListAssessmentPackagesRequest](../../pkg/models/operations/listassessmentpackagesrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.ListAssessmentPackagesResponse](../../pkg/models/operations/listassessmentpackagesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListVerificationPackages

Returns a list of VerificationPackages. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listVerificationPackages" method="get" path="/verification/{connection_id}/package" -->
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

    res, err := s.Package.ListVerificationPackages(ctx, operations.ListVerificationPackagesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.VerificationPackages != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                    | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                                        | :heavy_check_mark:                                                                                           | The context to use for the request.                                                                          |
| `request`                                                                                                    | [operations.ListVerificationPackagesRequest](../../pkg/models/operations/listverificationpackagesrequest.md) | :heavy_check_mark:                                                                                           | The request object to use for the request.                                                                   |
| `opts`                                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                                 | :heavy_minus_sign:                                                                                           | The options for this request.                                                                                |

### Response

**[*operations.ListVerificationPackagesResponse](../../pkg/models/operations/listverificationpackagesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchAssessmentPackage

Update an assessment package

### Example Usage

<!-- UsageSnippet language="go" operationID="patchAssessmentPackage" method="patch" path="/assessment/{connection_id}/package/{id}" example="assessment_package" -->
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

    res, err := s.Package.PatchAssessmentPackage(ctx, operations.PatchAssessmentPackageRequest{
        AssessmentPackage: shared.AssessmentPackage{
            Aliases: []string{
                "ancilla",
            },
            CreatedAt: types.MustNewTimeFromString("2022-11-18T19:48:39.433Z"),
            Description: unifiedgosdk.Pointer("Urbs tergiversatio admitto summa accusator."),
            HasRedirectURL: unifiedgosdk.Pointer(true),
            HasTargetURL: unifiedgosdk.Pointer(false),
            ID: unifiedgosdk.Pointer("a70e10bb-48f3-4e52-b651-a68a0f4f5913"),
            InfoURL: unifiedgosdk.Pointer("https://unkempt-habit.net"),
            IntegrationTypes: []string{
                "tabesco",
            },
            MaxScore: unifiedgosdk.Pointer[float64](22.0),
            Metadata: []shared.AssessmentMetadata{},
            Name: unifiedgosdk.Pointer("Doloremque vigor surgo tabella cupiditas abduco clarus clamo consectetur averto."),
            NeedsIPAddress: unifiedgosdk.Pointer(true),
            Parameters: []shared.AssessmentParameter{},
            Regions: []shared.AssessmentPackageRegion{},
            Tags: []string{
                "eos",
            },
            Type: shared.AssessmentPackageTypeVideoInterview,
            UpdatedAt: types.MustNewTimeFromString("2023-10-09T16:06:15.730Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AssessmentPackage != nil {
        switch res.AssessmentPackage.Mapped.Type {
            case shared.AssessmentPackageMappedTypeMapOfAny:
                // res.AssessmentPackage.Mapped.MapOfAny is populated
            case shared.AssessmentPackageMappedTypeStr:
                // res.AssessmentPackage.Mapped.Str is populated
            case shared.AssessmentPackageMappedTypeNumber:
                // res.AssessmentPackage.Mapped.Number is populated
            case shared.AssessmentPackageMappedTypeBoolean:
                // res.AssessmentPackage.Mapped.Boolean is populated
            case shared.AssessmentPackageMappedTypeArrayOfAssessmentPackage5:
                // res.AssessmentPackage.Mapped.ArrayOfAssessmentPackage5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.PatchAssessmentPackageRequest](../../pkg/models/operations/patchassessmentpackagerequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.PatchAssessmentPackageResponse](../../pkg/models/operations/patchassessmentpackageresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveAssessmentPackage

Delete an assessment package

### Example Usage

<!-- UsageSnippet language="go" operationID="removeAssessmentPackage" method="delete" path="/assessment/{connection_id}/package/{id}" -->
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

    res, err := s.Package.RemoveAssessmentPackage(ctx, operations.RemoveAssessmentPackageRequest{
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
| `request`                                                                                                  | [operations.RemoveAssessmentPackageRequest](../../pkg/models/operations/removeassessmentpackagerequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.RemoveAssessmentPackageResponse](../../pkg/models/operations/removeassessmentpackageresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateAssessmentPackage

Update an assessment package

### Example Usage

<!-- UsageSnippet language="go" operationID="updateAssessmentPackage" method="put" path="/assessment/{connection_id}/package/{id}" example="assessment_package" -->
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

    res, err := s.Package.UpdateAssessmentPackage(ctx, operations.UpdateAssessmentPackageRequest{
        AssessmentPackage: shared.AssessmentPackage{
            Aliases: []string{
                "ancilla",
            },
            CreatedAt: types.MustNewTimeFromString("2022-11-18T19:48:39.433Z"),
            Description: unifiedgosdk.Pointer("Urbs tergiversatio admitto summa accusator."),
            HasRedirectURL: unifiedgosdk.Pointer(true),
            HasTargetURL: unifiedgosdk.Pointer(false),
            ID: unifiedgosdk.Pointer("a70e10bb-48f3-4e52-b651-a68a0f4f5913"),
            InfoURL: unifiedgosdk.Pointer("https://unkempt-habit.net"),
            IntegrationTypes: []string{
                "tabesco",
            },
            MaxScore: unifiedgosdk.Pointer[float64](22.0),
            Metadata: []shared.AssessmentMetadata{},
            Name: unifiedgosdk.Pointer("Doloremque vigor surgo tabella cupiditas abduco clarus clamo consectetur averto."),
            NeedsIPAddress: unifiedgosdk.Pointer(true),
            Parameters: []shared.AssessmentParameter{},
            Regions: []shared.AssessmentPackageRegion{},
            Tags: []string{
                "eos",
            },
            Type: shared.AssessmentPackageTypeVideoInterview,
            UpdatedAt: types.MustNewTimeFromString("2023-10-09T16:06:15.730Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AssessmentPackage != nil {
        switch res.AssessmentPackage.Mapped.Type {
            case shared.AssessmentPackageMappedTypeMapOfAny:
                // res.AssessmentPackage.Mapped.MapOfAny is populated
            case shared.AssessmentPackageMappedTypeStr:
                // res.AssessmentPackage.Mapped.Str is populated
            case shared.AssessmentPackageMappedTypeNumber:
                // res.AssessmentPackage.Mapped.Number is populated
            case shared.AssessmentPackageMappedTypeBoolean:
                // res.AssessmentPackage.Mapped.Boolean is populated
            case shared.AssessmentPackageMappedTypeArrayOfAssessmentPackage5:
                // res.AssessmentPackage.Mapped.ArrayOfAssessmentPackage5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                      | :heavy_check_mark:                                                                                         | The context to use for the request.                                                                        |
| `request`                                                                                                  | [operations.UpdateAssessmentPackageRequest](../../pkg/models/operations/updateassessmentpackagerequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.UpdateAssessmentPackageResponse](../../pkg/models/operations/updateassessmentpackageresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |