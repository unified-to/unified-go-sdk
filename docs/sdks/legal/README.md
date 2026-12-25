# Legal

## Overview

### Available Operations

* [CreateLegalExpense](#createlegalexpense) - Create an expense
* [CreateLegalMatter](#createlegalmatter) - Create a matter
* [CreateLegalPracticearea](#createlegalpracticearea) - Create a practicearea
* [CreateLegalTimeentry](#createlegaltimeentry) - Create a timeentry
* [GetLegalExpense](#getlegalexpense) - Retrieve an expense
* [GetLegalMatter](#getlegalmatter) - Retrieve a matter
* [GetLegalPracticearea](#getlegalpracticearea) - Retrieve a practicearea
* [GetLegalTimeentry](#getlegaltimeentry) - Retrieve a timeentry
* [ListLegalExpenses](#listlegalexpenses) - List all expenses
* [ListLegalMatters](#listlegalmatters) - List all matters
* [ListLegalPracticeareas](#listlegalpracticeareas) - List all practiceareas
* [ListLegalTimeentries](#listlegaltimeentries) - List all timeentries
* [PatchLegalExpense](#patchlegalexpense) - Update an expense
* [PatchLegalMatter](#patchlegalmatter) - Update a matter
* [PatchLegalPracticearea](#patchlegalpracticearea) - Update a practicearea
* [PatchLegalTimeentry](#patchlegaltimeentry) - Update a timeentry
* [RemoveLegalExpense](#removelegalexpense) - Remove an expense
* [RemoveLegalMatter](#removelegalmatter) - Remove a matter
* [RemoveLegalPracticearea](#removelegalpracticearea) - Remove a practicearea
* [RemoveLegalTimeentry](#removelegaltimeentry) - Remove a timeentry
* [UpdateLegalExpense](#updatelegalexpense) - Update an expense
* [UpdateLegalMatter](#updatelegalmatter) - Update a matter
* [UpdateLegalPracticearea](#updatelegalpracticearea) - Update a practicearea
* [UpdateLegalTimeentry](#updatelegaltimeentry) - Update a timeentry

## CreateLegalExpense

Creates a LegalExpense. Provide the unified LegalExpense fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created LegalExpense.

### Example Usage

<!-- UsageSnippet language="go" operationID="createLegalExpense" method="post" path="/legal/{connection_id}/expense" example="legal_expense" -->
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

    res, err := s.Legal.CreateLegalExpense(ctx, operations.CreateLegalExpenseRequest{
        LegalExpense: shared.LegalExpense{
            Category: unifiedgosdk.Pointer("Baby"),
            CreatedAt: types.MustNewTimeFromString("2020-11-08T00:41:42.356Z"),
            Currency: unifiedgosdk.Pointer("GBP"),
            Description: unifiedgosdk.Pointer("Nihil sono villa voluptate cohibeo quas volo succurro."),
            ID: unifiedgosdk.Pointer("d5aa997d-17fa-4410-bf8c-8391d3993a43"),
            IncurredAt: types.MustNewTimeFromString("2020-11-08T00:41:42.356Z"),
            IsBilled: unifiedgosdk.Pointer(false),
            Metadata: []shared.LegalMetadata{},
            PriceAmount: unifiedgosdk.Pointer[float64](100.0),
            Quantity: unifiedgosdk.Pointer[float64](3.0),
            TotalAmount: unifiedgosdk.Pointer[float64](300.0),
            Type: shared.LegalExpenseTypeOther.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-05-06T23:43:54.480Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.LegalExpense != nil {
        switch res.LegalExpense.Mapped.Type {
            case shared.LegalExpenseMappedTypeMapOfAny:
                // res.LegalExpense.Mapped.MapOfAny is populated
            case shared.LegalExpenseMappedTypeStr:
                // res.LegalExpense.Mapped.Str is populated
            case shared.LegalExpenseMappedTypeNumber:
                // res.LegalExpense.Mapped.Number is populated
            case shared.LegalExpenseMappedTypeBoolean:
                // res.LegalExpense.Mapped.Boolean is populated
            case shared.LegalExpenseMappedTypeArrayOfLegalExpense5:
                // res.LegalExpense.Mapped.ArrayOfLegalExpense5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.CreateLegalExpenseRequest](../../pkg/models/operations/createlegalexpenserequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.CreateLegalExpenseResponse](../../pkg/models/operations/createlegalexpenseresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreateLegalMatter

Creates a LegalMatter. Provide the unified LegalMatter fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created LegalMatter.

### Example Usage

<!-- UsageSnippet language="go" operationID="createLegalMatter" method="post" path="/legal/{connection_id}/matter" example="legal_matter" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/types"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Legal.CreateLegalMatter(ctx, operations.CreateLegalMatterRequest{
        LegalMatter: shared.LegalMatter{
            BillingMethod: shared.BillingMethodOther.ToPointer(),
            ClientReference: unifiedgosdk.Pointer("7eNvWdA5"),
            CompanyIds: []string{},
            ContactIds: []string{},
            CreatedAt: types.MustNewTimeFromString("2023-05-28T04:10:42.375Z"),
            Currency: unifiedgosdk.Pointer("CRC"),
            Description: unifiedgosdk.Pointer("Arma currus curiositas utilis decor color summa peior occaecati."),
            ID: unifiedgosdk.Pointer("dd627381-4915-42fb-b33f-906a4870f16c"),
            Metadata: []shared.LegalMetadata{},
            Name: unifiedgosdk.Pointer("Spinka v. Dickinson Inc"),
            Number: unifiedgosdk.Pointer("2023-3062"),
            OpenedAt: types.MustNewTimeFromString("2023-07-07T06:06:08.765Z"),
            Parties: []shared.LegalParty{
                shared.LegalParty{
                    Description: unifiedgosdk.Pointer("Tremayne Spinka"),
                    Role: shared.LegalPartyRoleExpert.ToPointer(),
                },
            },
            Stage: unifiedgosdk.Pointer("recusandae"),
            Status: shared.LegalMatterStatusOpen.ToPointer(),
            StatuteOfLimitationsAt: types.MustNewTimeFromString("2029-10-14T05:33:46.570Z"),
            UpdatedAt: types.MustNewTimeFromString("2023-07-20T01:08:03.699Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.LegalMatter != nil {
        switch res.LegalMatter.Mapped.Type {
            case shared.LegalMatterMappedTypeMapOfAny:
                // res.LegalMatter.Mapped.MapOfAny is populated
            case shared.LegalMatterMappedTypeStr:
                // res.LegalMatter.Mapped.Str is populated
            case shared.LegalMatterMappedTypeNumber:
                // res.LegalMatter.Mapped.Number is populated
            case shared.LegalMatterMappedTypeBoolean:
                // res.LegalMatter.Mapped.Boolean is populated
            case shared.LegalMatterMappedTypeArrayOfLegalMatter5:
                // res.LegalMatter.Mapped.ArrayOfLegalMatter5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.CreateLegalMatterRequest](../../pkg/models/operations/createlegalmatterrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.CreateLegalMatterResponse](../../pkg/models/operations/createlegalmatterresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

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

    res, err := s.Legal.CreateLegalPracticearea(ctx, operations.CreateLegalPracticeareaRequest{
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

## CreateLegalTimeentry

Creates a LegalTimeentry. Provide the unified LegalTimeentry fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created LegalTimeentry.

### Example Usage

<!-- UsageSnippet language="go" operationID="createLegalTimeentry" method="post" path="/legal/{connection_id}/timeentry" example="legal_timeentry" -->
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

    res, err := s.Legal.CreateLegalTimeentry(ctx, operations.CreateLegalTimeentryRequest{
        LegalTimeentry: shared.LegalTimeentry{
            BillableMinutes: unifiedgosdk.Pointer[float64](390.0),
            CreatedAt: types.MustNewTimeFromString("2022-05-06T03:26:03.756Z"),
            Currency: unifiedgosdk.Pointer("JOD"),
            Description: unifiedgosdk.Pointer("Torrens volaticus comburo."),
            ID: unifiedgosdk.Pointer("9347055a-e94c-4bbc-a169-f8e9003e5b66"),
            IsBillable: unifiedgosdk.Pointer(true),
            Metadata: []shared.LegalMetadata{},
            Minutes: unifiedgosdk.Pointer[float64](390.0),
            RateAmount: unifiedgosdk.Pointer[float64](637.0),
            TotalAmount: unifiedgosdk.Pointer[float64](4140.5),
            UpdatedAt: types.MustNewTimeFromString("2022-07-02T06:22:16.963Z"),
            WorkedAt: types.MustNewTimeFromString("2022-05-06T03:26:03.756Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.LegalTimeentry != nil {
        switch res.LegalTimeentry.Mapped.Type {
            case shared.LegalTimeentryMappedTypeMapOfAny:
                // res.LegalTimeentry.Mapped.MapOfAny is populated
            case shared.LegalTimeentryMappedTypeStr:
                // res.LegalTimeentry.Mapped.Str is populated
            case shared.LegalTimeentryMappedTypeNumber:
                // res.LegalTimeentry.Mapped.Number is populated
            case shared.LegalTimeentryMappedTypeBoolean:
                // res.LegalTimeentry.Mapped.Boolean is populated
            case shared.LegalTimeentryMappedTypeArrayOfLegalTimeentry5:
                // res.LegalTimeentry.Mapped.ArrayOfLegalTimeentry5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.CreateLegalTimeentryRequest](../../pkg/models/operations/createlegaltimeentryrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.CreateLegalTimeentryResponse](../../pkg/models/operations/createlegaltimeentryresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetLegalExpense

Retrieves a single LegalExpense by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getLegalExpense" method="get" path="/legal/{connection_id}/expense/{id}" -->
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

    res, err := s.Legal.GetLegalExpense(ctx, operations.GetLegalExpenseRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.LegalExpense != nil {
        switch res.LegalExpense.Mapped.Type {
            case shared.LegalExpenseMappedTypeMapOfAny:
                // res.LegalExpense.Mapped.MapOfAny is populated
            case shared.LegalExpenseMappedTypeStr:
                // res.LegalExpense.Mapped.Str is populated
            case shared.LegalExpenseMappedTypeNumber:
                // res.LegalExpense.Mapped.Number is populated
            case shared.LegalExpenseMappedTypeBoolean:
                // res.LegalExpense.Mapped.Boolean is populated
            case shared.LegalExpenseMappedTypeArrayOfLegalExpense5:
                // res.LegalExpense.Mapped.ArrayOfLegalExpense5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.GetLegalExpenseRequest](../../pkg/models/operations/getlegalexpenserequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.GetLegalExpenseResponse](../../pkg/models/operations/getlegalexpenseresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetLegalMatter

Retrieves a single LegalMatter by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getLegalMatter" method="get" path="/legal/{connection_id}/matter/{id}" -->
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

    res, err := s.Legal.GetLegalMatter(ctx, operations.GetLegalMatterRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.LegalMatter != nil {
        switch res.LegalMatter.Mapped.Type {
            case shared.LegalMatterMappedTypeMapOfAny:
                // res.LegalMatter.Mapped.MapOfAny is populated
            case shared.LegalMatterMappedTypeStr:
                // res.LegalMatter.Mapped.Str is populated
            case shared.LegalMatterMappedTypeNumber:
                // res.LegalMatter.Mapped.Number is populated
            case shared.LegalMatterMappedTypeBoolean:
                // res.LegalMatter.Mapped.Boolean is populated
            case shared.LegalMatterMappedTypeArrayOfLegalMatter5:
                // res.LegalMatter.Mapped.ArrayOfLegalMatter5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.GetLegalMatterRequest](../../pkg/models/operations/getlegalmatterrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.GetLegalMatterResponse](../../pkg/models/operations/getlegalmatterresponse.md), error**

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

    res, err := s.Legal.GetLegalPracticearea(ctx, operations.GetLegalPracticeareaRequest{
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

## GetLegalTimeentry

Retrieves a single LegalTimeentry by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getLegalTimeentry" method="get" path="/legal/{connection_id}/timeentry/{id}" -->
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

    res, err := s.Legal.GetLegalTimeentry(ctx, operations.GetLegalTimeentryRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.LegalTimeentry != nil {
        switch res.LegalTimeentry.Mapped.Type {
            case shared.LegalTimeentryMappedTypeMapOfAny:
                // res.LegalTimeentry.Mapped.MapOfAny is populated
            case shared.LegalTimeentryMappedTypeStr:
                // res.LegalTimeentry.Mapped.Str is populated
            case shared.LegalTimeentryMappedTypeNumber:
                // res.LegalTimeentry.Mapped.Number is populated
            case shared.LegalTimeentryMappedTypeBoolean:
                // res.LegalTimeentry.Mapped.Boolean is populated
            case shared.LegalTimeentryMappedTypeArrayOfLegalTimeentry5:
                // res.LegalTimeentry.Mapped.ArrayOfLegalTimeentry5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.GetLegalTimeentryRequest](../../pkg/models/operations/getlegaltimeentryrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.GetLegalTimeentryResponse](../../pkg/models/operations/getlegaltimeentryresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListLegalExpenses

Returns a list of LegalExpenses. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listLegalExpenses" method="get" path="/legal/{connection_id}/expense" -->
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

    res, err := s.Legal.ListLegalExpenses(ctx, operations.ListLegalExpensesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.LegalExpenses != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.ListLegalExpensesRequest](../../pkg/models/operations/listlegalexpensesrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.ListLegalExpensesResponse](../../pkg/models/operations/listlegalexpensesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListLegalMatters

Returns a list of LegalMatters. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listLegalMatters" method="get" path="/legal/{connection_id}/matter" -->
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

    res, err := s.Legal.ListLegalMatters(ctx, operations.ListLegalMattersRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.LegalMatters != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.ListLegalMattersRequest](../../pkg/models/operations/listlegalmattersrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.ListLegalMattersResponse](../../pkg/models/operations/listlegalmattersresponse.md), error**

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

    res, err := s.Legal.ListLegalPracticeareas(ctx, operations.ListLegalPracticeareasRequest{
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

## ListLegalTimeentries

Returns a list of LegalTimeentries. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listLegalTimeentries" method="get" path="/legal/{connection_id}/timeentry" -->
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

    res, err := s.Legal.ListLegalTimeentries(ctx, operations.ListLegalTimeentriesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.LegalTimeentries != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.ListLegalTimeentriesRequest](../../pkg/models/operations/listlegaltimeentriesrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.ListLegalTimeentriesResponse](../../pkg/models/operations/listlegaltimeentriesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchLegalExpense

Updates the LegalExpense identified by `id`. Provide the unified LegalExpense fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchLegalExpense" method="patch" path="/legal/{connection_id}/expense/{id}" example="legal_expense" -->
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

    res, err := s.Legal.PatchLegalExpense(ctx, operations.PatchLegalExpenseRequest{
        LegalExpense: shared.LegalExpense{
            Category: unifiedgosdk.Pointer("Baby"),
            CreatedAt: types.MustNewTimeFromString("2020-11-08T00:41:42.356Z"),
            Currency: unifiedgosdk.Pointer("GBP"),
            Description: unifiedgosdk.Pointer("Nihil sono villa voluptate cohibeo quas volo succurro."),
            ID: unifiedgosdk.Pointer("7e561ebb-b63e-4f99-87e7-edb3007db5d7"),
            IncurredAt: types.MustNewTimeFromString("2020-11-08T00:41:42.356Z"),
            IsBilled: unifiedgosdk.Pointer(false),
            Metadata: []shared.LegalMetadata{},
            PriceAmount: unifiedgosdk.Pointer[float64](100.0),
            Quantity: unifiedgosdk.Pointer[float64](3.0),
            TotalAmount: unifiedgosdk.Pointer[float64](300.0),
            Type: shared.LegalExpenseTypeOther.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-05-06T23:43:54.483Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.LegalExpense != nil {
        switch res.LegalExpense.Mapped.Type {
            case shared.LegalExpenseMappedTypeMapOfAny:
                // res.LegalExpense.Mapped.MapOfAny is populated
            case shared.LegalExpenseMappedTypeStr:
                // res.LegalExpense.Mapped.Str is populated
            case shared.LegalExpenseMappedTypeNumber:
                // res.LegalExpense.Mapped.Number is populated
            case shared.LegalExpenseMappedTypeBoolean:
                // res.LegalExpense.Mapped.Boolean is populated
            case shared.LegalExpenseMappedTypeArrayOfLegalExpense5:
                // res.LegalExpense.Mapped.ArrayOfLegalExpense5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.PatchLegalExpenseRequest](../../pkg/models/operations/patchlegalexpenserequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.PatchLegalExpenseResponse](../../pkg/models/operations/patchlegalexpenseresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchLegalMatter

Updates the LegalMatter identified by `id`. Provide the unified LegalMatter fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchLegalMatter" method="patch" path="/legal/{connection_id}/matter/{id}" example="legal_matter" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/types"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Legal.PatchLegalMatter(ctx, operations.PatchLegalMatterRequest{
        LegalMatter: shared.LegalMatter{
            BillingMethod: shared.BillingMethodOther.ToPointer(),
            ClientReference: unifiedgosdk.Pointer("7eNvWdA5"),
            CompanyIds: []string{},
            ContactIds: []string{},
            CreatedAt: types.MustNewTimeFromString("2023-05-28T04:10:42.375Z"),
            Currency: unifiedgosdk.Pointer("CRC"),
            Description: unifiedgosdk.Pointer("Arma currus curiositas utilis decor color summa peior occaecati."),
            ID: unifiedgosdk.Pointer("82fef62b-0254-47f4-857d-82da36362365"),
            Metadata: []shared.LegalMetadata{},
            Name: unifiedgosdk.Pointer("Spinka v. Dickinson Inc"),
            Number: unifiedgosdk.Pointer("2023-3062"),
            OpenedAt: types.MustNewTimeFromString("2023-07-07T06:06:08.765Z"),
            Parties: []shared.LegalParty{
                shared.LegalParty{
                    Description: unifiedgosdk.Pointer("Tremayne Spinka"),
                    Role: shared.LegalPartyRoleExpert.ToPointer(),
                },
            },
            Stage: unifiedgosdk.Pointer("recusandae"),
            Status: shared.LegalMatterStatusOpen.ToPointer(),
            StatuteOfLimitationsAt: types.MustNewTimeFromString("2029-10-14T05:33:46.582Z"),
            UpdatedAt: types.MustNewTimeFromString("2023-07-20T01:08:03.699Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.LegalMatter != nil {
        switch res.LegalMatter.Mapped.Type {
            case shared.LegalMatterMappedTypeMapOfAny:
                // res.LegalMatter.Mapped.MapOfAny is populated
            case shared.LegalMatterMappedTypeStr:
                // res.LegalMatter.Mapped.Str is populated
            case shared.LegalMatterMappedTypeNumber:
                // res.LegalMatter.Mapped.Number is populated
            case shared.LegalMatterMappedTypeBoolean:
                // res.LegalMatter.Mapped.Boolean is populated
            case shared.LegalMatterMappedTypeArrayOfLegalMatter5:
                // res.LegalMatter.Mapped.ArrayOfLegalMatter5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.PatchLegalMatterRequest](../../pkg/models/operations/patchlegalmatterrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.PatchLegalMatterResponse](../../pkg/models/operations/patchlegalmatterresponse.md), error**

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

    res, err := s.Legal.PatchLegalPracticearea(ctx, operations.PatchLegalPracticeareaRequest{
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

## PatchLegalTimeentry

Updates the LegalTimeentry identified by `id`. Provide the unified LegalTimeentry fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchLegalTimeentry" method="patch" path="/legal/{connection_id}/timeentry/{id}" example="legal_timeentry" -->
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

    res, err := s.Legal.PatchLegalTimeentry(ctx, operations.PatchLegalTimeentryRequest{
        LegalTimeentry: shared.LegalTimeentry{
            BillableMinutes: unifiedgosdk.Pointer[float64](390.0),
            CreatedAt: types.MustNewTimeFromString("2022-05-06T03:26:03.756Z"),
            Currency: unifiedgosdk.Pointer("JOD"),
            Description: unifiedgosdk.Pointer("Torrens volaticus comburo."),
            ID: unifiedgosdk.Pointer("c09ad45d-2b25-464e-8c1a-f37667963758"),
            IsBillable: unifiedgosdk.Pointer(true),
            Metadata: []shared.LegalMetadata{},
            Minutes: unifiedgosdk.Pointer[float64](390.0),
            RateAmount: unifiedgosdk.Pointer[float64](637.0),
            TotalAmount: unifiedgosdk.Pointer[float64](4140.5),
            UpdatedAt: types.MustNewTimeFromString("2022-07-02T06:22:16.963Z"),
            WorkedAt: types.MustNewTimeFromString("2022-05-06T03:26:03.756Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.LegalTimeentry != nil {
        switch res.LegalTimeentry.Mapped.Type {
            case shared.LegalTimeentryMappedTypeMapOfAny:
                // res.LegalTimeentry.Mapped.MapOfAny is populated
            case shared.LegalTimeentryMappedTypeStr:
                // res.LegalTimeentry.Mapped.Str is populated
            case shared.LegalTimeentryMappedTypeNumber:
                // res.LegalTimeentry.Mapped.Number is populated
            case shared.LegalTimeentryMappedTypeBoolean:
                // res.LegalTimeentry.Mapped.Boolean is populated
            case shared.LegalTimeentryMappedTypeArrayOfLegalTimeentry5:
                // res.LegalTimeentry.Mapped.ArrayOfLegalTimeentry5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.PatchLegalTimeentryRequest](../../pkg/models/operations/patchlegaltimeentryrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.PatchLegalTimeentryResponse](../../pkg/models/operations/patchlegaltimeentryresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveLegalExpense

Deletes the LegalExpense identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeLegalExpense" method="delete" path="/legal/{connection_id}/expense/{id}" -->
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

    res, err := s.Legal.RemoveLegalExpense(ctx, operations.RemoveLegalExpenseRequest{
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
| `request`                                                                                        | [operations.RemoveLegalExpenseRequest](../../pkg/models/operations/removelegalexpenserequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.RemoveLegalExpenseResponse](../../pkg/models/operations/removelegalexpenseresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveLegalMatter

Deletes the LegalMatter identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeLegalMatter" method="delete" path="/legal/{connection_id}/matter/{id}" -->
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

    res, err := s.Legal.RemoveLegalMatter(ctx, operations.RemoveLegalMatterRequest{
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

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.RemoveLegalMatterRequest](../../pkg/models/operations/removelegalmatterrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.RemoveLegalMatterResponse](../../pkg/models/operations/removelegalmatterresponse.md), error**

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

    res, err := s.Legal.RemoveLegalPracticearea(ctx, operations.RemoveLegalPracticeareaRequest{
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

## RemoveLegalTimeentry

Deletes the LegalTimeentry identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeLegalTimeentry" method="delete" path="/legal/{connection_id}/timeentry/{id}" -->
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

    res, err := s.Legal.RemoveLegalTimeentry(ctx, operations.RemoveLegalTimeentryRequest{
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

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.RemoveLegalTimeentryRequest](../../pkg/models/operations/removelegaltimeentryrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.RemoveLegalTimeentryResponse](../../pkg/models/operations/removelegaltimeentryresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateLegalExpense

Updates the LegalExpense identified by `id`. Provide the unified LegalExpense fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateLegalExpense" method="put" path="/legal/{connection_id}/expense/{id}" example="legal_expense" -->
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

    res, err := s.Legal.UpdateLegalExpense(ctx, operations.UpdateLegalExpenseRequest{
        LegalExpense: shared.LegalExpense{
            Category: unifiedgosdk.Pointer("Baby"),
            CreatedAt: types.MustNewTimeFromString("2020-11-08T00:41:42.356Z"),
            Currency: unifiedgosdk.Pointer("GBP"),
            Description: unifiedgosdk.Pointer("Nihil sono villa voluptate cohibeo quas volo succurro."),
            ID: unifiedgosdk.Pointer("7e561ebb-b63e-4f99-87e7-edb3007db5d7"),
            IncurredAt: types.MustNewTimeFromString("2020-11-08T00:41:42.356Z"),
            IsBilled: unifiedgosdk.Pointer(false),
            Metadata: []shared.LegalMetadata{},
            PriceAmount: unifiedgosdk.Pointer[float64](100.0),
            Quantity: unifiedgosdk.Pointer[float64](3.0),
            TotalAmount: unifiedgosdk.Pointer[float64](300.0),
            Type: shared.LegalExpenseTypeOther.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-05-06T23:43:54.483Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.LegalExpense != nil {
        switch res.LegalExpense.Mapped.Type {
            case shared.LegalExpenseMappedTypeMapOfAny:
                // res.LegalExpense.Mapped.MapOfAny is populated
            case shared.LegalExpenseMappedTypeStr:
                // res.LegalExpense.Mapped.Str is populated
            case shared.LegalExpenseMappedTypeNumber:
                // res.LegalExpense.Mapped.Number is populated
            case shared.LegalExpenseMappedTypeBoolean:
                // res.LegalExpense.Mapped.Boolean is populated
            case shared.LegalExpenseMappedTypeArrayOfLegalExpense5:
                // res.LegalExpense.Mapped.ArrayOfLegalExpense5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.UpdateLegalExpenseRequest](../../pkg/models/operations/updatelegalexpenserequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.UpdateLegalExpenseResponse](../../pkg/models/operations/updatelegalexpenseresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateLegalMatter

Updates the LegalMatter identified by `id`. Provide the unified LegalMatter fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateLegalMatter" method="put" path="/legal/{connection_id}/matter/{id}" example="legal_matter" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/types"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Legal.UpdateLegalMatter(ctx, operations.UpdateLegalMatterRequest{
        LegalMatter: shared.LegalMatter{
            BillingMethod: shared.BillingMethodOther.ToPointer(),
            ClientReference: unifiedgosdk.Pointer("7eNvWdA5"),
            CompanyIds: []string{},
            ContactIds: []string{},
            CreatedAt: types.MustNewTimeFromString("2023-05-28T04:10:42.375Z"),
            Currency: unifiedgosdk.Pointer("CRC"),
            Description: unifiedgosdk.Pointer("Arma currus curiositas utilis decor color summa peior occaecati."),
            ID: unifiedgosdk.Pointer("82fef62b-0254-47f4-857d-82da36362365"),
            Metadata: []shared.LegalMetadata{},
            Name: unifiedgosdk.Pointer("Spinka v. Dickinson Inc"),
            Number: unifiedgosdk.Pointer("2023-3062"),
            OpenedAt: types.MustNewTimeFromString("2023-07-07T06:06:08.765Z"),
            Parties: []shared.LegalParty{
                shared.LegalParty{
                    Description: unifiedgosdk.Pointer("Tremayne Spinka"),
                    Role: shared.LegalPartyRoleExpert.ToPointer(),
                },
            },
            Stage: unifiedgosdk.Pointer("recusandae"),
            Status: shared.LegalMatterStatusOpen.ToPointer(),
            StatuteOfLimitationsAt: types.MustNewTimeFromString("2029-10-14T05:33:46.582Z"),
            UpdatedAt: types.MustNewTimeFromString("2023-07-20T01:08:03.699Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.LegalMatter != nil {
        switch res.LegalMatter.Mapped.Type {
            case shared.LegalMatterMappedTypeMapOfAny:
                // res.LegalMatter.Mapped.MapOfAny is populated
            case shared.LegalMatterMappedTypeStr:
                // res.LegalMatter.Mapped.Str is populated
            case shared.LegalMatterMappedTypeNumber:
                // res.LegalMatter.Mapped.Number is populated
            case shared.LegalMatterMappedTypeBoolean:
                // res.LegalMatter.Mapped.Boolean is populated
            case shared.LegalMatterMappedTypeArrayOfLegalMatter5:
                // res.LegalMatter.Mapped.ArrayOfLegalMatter5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.UpdateLegalMatterRequest](../../pkg/models/operations/updatelegalmatterrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.UpdateLegalMatterResponse](../../pkg/models/operations/updatelegalmatterresponse.md), error**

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

    res, err := s.Legal.UpdateLegalPracticearea(ctx, operations.UpdateLegalPracticeareaRequest{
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

## UpdateLegalTimeentry

Updates the LegalTimeentry identified by `id`. Provide the unified LegalTimeentry fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateLegalTimeentry" method="put" path="/legal/{connection_id}/timeentry/{id}" example="legal_timeentry" -->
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

    res, err := s.Legal.UpdateLegalTimeentry(ctx, operations.UpdateLegalTimeentryRequest{
        LegalTimeentry: shared.LegalTimeentry{
            BillableMinutes: unifiedgosdk.Pointer[float64](390.0),
            CreatedAt: types.MustNewTimeFromString("2022-05-06T03:26:03.756Z"),
            Currency: unifiedgosdk.Pointer("JOD"),
            Description: unifiedgosdk.Pointer("Torrens volaticus comburo."),
            ID: unifiedgosdk.Pointer("c09ad45d-2b25-464e-8c1a-f37667963758"),
            IsBillable: unifiedgosdk.Pointer(true),
            Metadata: []shared.LegalMetadata{},
            Minutes: unifiedgosdk.Pointer[float64](390.0),
            RateAmount: unifiedgosdk.Pointer[float64](637.0),
            TotalAmount: unifiedgosdk.Pointer[float64](4140.5),
            UpdatedAt: types.MustNewTimeFromString("2022-07-02T06:22:16.963Z"),
            WorkedAt: types.MustNewTimeFromString("2022-05-06T03:26:03.756Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.LegalTimeentry != nil {
        switch res.LegalTimeentry.Mapped.Type {
            case shared.LegalTimeentryMappedTypeMapOfAny:
                // res.LegalTimeentry.Mapped.MapOfAny is populated
            case shared.LegalTimeentryMappedTypeStr:
                // res.LegalTimeentry.Mapped.Str is populated
            case shared.LegalTimeentryMappedTypeNumber:
                // res.LegalTimeentry.Mapped.Number is populated
            case shared.LegalTimeentryMappedTypeBoolean:
                // res.LegalTimeentry.Mapped.Boolean is populated
            case shared.LegalTimeentryMappedTypeArrayOfLegalTimeentry5:
                // res.LegalTimeentry.Mapped.ArrayOfLegalTimeentry5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.UpdateLegalTimeentryRequest](../../pkg/models/operations/updatelegaltimeentryrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.UpdateLegalTimeentryResponse](../../pkg/models/operations/updatelegaltimeentryresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |