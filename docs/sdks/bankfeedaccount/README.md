# Bankfeedaccount

## Overview

### Available Operations

* [CreateAccountingBankfeedaccount](#createaccountingbankfeedaccount) - Create a bankfeedaccount
* [GetAccountingBankfeedaccount](#getaccountingbankfeedaccount) - Retrieve a bankfeedaccount
* [ListAccountingBankfeedaccounts](#listaccountingbankfeedaccounts) - List all bankfeedaccounts
* [PatchAccountingBankfeedaccount](#patchaccountingbankfeedaccount) - Update a bankfeedaccount
* [RemoveAccountingBankfeedaccount](#removeaccountingbankfeedaccount) - Remove a bankfeedaccount
* [UpdateAccountingBankfeedaccount](#updateaccountingbankfeedaccount) - Update a bankfeedaccount

## CreateAccountingBankfeedaccount

Creates a AccountingBankfeedaccount. Provide the unified AccountingBankfeedaccount fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AccountingBankfeedaccount.

### Example Usage

<!-- UsageSnippet language="go" operationID="createAccountingBankfeedaccount" method="post" path="/accounting/{connection_id}/bankfeedaccount" example="accounting_bankfeedaccount" -->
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

    res, err := s.Bankfeedaccount.CreateAccountingBankfeedaccount(ctx, operations.CreateAccountingBankfeedaccountRequest{
        AccountingBankfeedaccount: shared.AccountingBankfeedaccount{
            AccountNumber: unifiedgosdk.Pointer("69722811"),
            AccountNumberLast4: unifiedgosdk.Pointer("2811"),
            AccountType: shared.AccountTypeLoan.ToPointer(),
            Balance: unifiedgosdk.Pointer[float64](49437.0),
            BankName: unifiedgosdk.Pointer("Wells Fargo"),
            CreatedAt: types.MustNewTimeFromString("2022-10-31T16:42:19.277Z"),
            Currency: unifiedgosdk.Pointer("AUD"),
            FeedStartAt: types.MustNewTimeFromString("2022-10-31T16:42:19.277Z"),
            ID: unifiedgosdk.Pointer("0642ad1c-2f2b-4d8f-b83a-884232a2f81c"),
            Metadata: []shared.AccountingMetadata{},
            Name: unifiedgosdk.Pointer("Kirlin - Rowe Checking"),
            RoutingNumber: unifiedgosdk.Pointer("104153154"),
            Status: shared.AccountingBankfeedaccountStatusActive.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-05-18T08:48:01.260Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AccountingBankfeedaccount != nil {
        switch res.AccountingBankfeedaccount.Mapped.Type {
            case shared.AccountingBankfeedaccountMappedTypeMapOfAny:
                // res.AccountingBankfeedaccount.Mapped.MapOfAny is populated
            case shared.AccountingBankfeedaccountMappedTypeStr:
                // res.AccountingBankfeedaccount.Mapped.Str is populated
            case shared.AccountingBankfeedaccountMappedTypeNumber:
                // res.AccountingBankfeedaccount.Mapped.Number is populated
            case shared.AccountingBankfeedaccountMappedTypeBoolean:
                // res.AccountingBankfeedaccount.Mapped.Boolean is populated
            case shared.AccountingBankfeedaccountMappedTypeArrayOfAccountingBankfeedaccount5:
                // res.AccountingBankfeedaccount.Mapped.ArrayOfAccountingBankfeedaccount5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                                  | Type                                                                                                                       | Required                                                                                                                   | Description                                                                                                                |
| -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                                      | :heavy_check_mark:                                                                                                         | The context to use for the request.                                                                                        |
| `request`                                                                                                                  | [operations.CreateAccountingBankfeedaccountRequest](../../pkg/models/operations/createaccountingbankfeedaccountrequest.md) | :heavy_check_mark:                                                                                                         | The request object to use for the request.                                                                                 |
| `opts`                                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                                               | :heavy_minus_sign:                                                                                                         | The options for this request.                                                                                              |

### Response

**[*operations.CreateAccountingBankfeedaccountResponse](../../pkg/models/operations/createaccountingbankfeedaccountresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetAccountingBankfeedaccount

Retrieves a single AccountingBankfeedaccount by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getAccountingBankfeedaccount" method="get" path="/accounting/{connection_id}/bankfeedaccount/{id}" -->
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

    res, err := s.Bankfeedaccount.GetAccountingBankfeedaccount(ctx, operations.GetAccountingBankfeedaccountRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AccountingBankfeedaccount != nil {
        switch res.AccountingBankfeedaccount.Mapped.Type {
            case shared.AccountingBankfeedaccountMappedTypeMapOfAny:
                // res.AccountingBankfeedaccount.Mapped.MapOfAny is populated
            case shared.AccountingBankfeedaccountMappedTypeStr:
                // res.AccountingBankfeedaccount.Mapped.Str is populated
            case shared.AccountingBankfeedaccountMappedTypeNumber:
                // res.AccountingBankfeedaccount.Mapped.Number is populated
            case shared.AccountingBankfeedaccountMappedTypeBoolean:
                // res.AccountingBankfeedaccount.Mapped.Boolean is populated
            case shared.AccountingBankfeedaccountMappedTypeArrayOfAccountingBankfeedaccount5:
                // res.AccountingBankfeedaccount.Mapped.ArrayOfAccountingBankfeedaccount5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                            | Type                                                                                                                 | Required                                                                                                             | Description                                                                                                          |
| -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                                | :heavy_check_mark:                                                                                                   | The context to use for the request.                                                                                  |
| `request`                                                                                                            | [operations.GetAccountingBankfeedaccountRequest](../../pkg/models/operations/getaccountingbankfeedaccountrequest.md) | :heavy_check_mark:                                                                                                   | The request object to use for the request.                                                                           |
| `opts`                                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                                         | :heavy_minus_sign:                                                                                                   | The options for this request.                                                                                        |

### Response

**[*operations.GetAccountingBankfeedaccountResponse](../../pkg/models/operations/getaccountingbankfeedaccountresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListAccountingBankfeedaccounts

Returns a list of AccountingBankfeedaccounts. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listAccountingBankfeedaccounts" method="get" path="/accounting/{connection_id}/bankfeedaccount" -->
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

    res, err := s.Bankfeedaccount.ListAccountingBankfeedaccounts(ctx, operations.ListAccountingBankfeedaccountsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AccountingBankfeedaccounts != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                | Type                                                                                                                     | Required                                                                                                                 | Description                                                                                                              |
| ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                                    | :heavy_check_mark:                                                                                                       | The context to use for the request.                                                                                      |
| `request`                                                                                                                | [operations.ListAccountingBankfeedaccountsRequest](../../pkg/models/operations/listaccountingbankfeedaccountsrequest.md) | :heavy_check_mark:                                                                                                       | The request object to use for the request.                                                                               |
| `opts`                                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                                             | :heavy_minus_sign:                                                                                                       | The options for this request.                                                                                            |

### Response

**[*operations.ListAccountingBankfeedaccountsResponse](../../pkg/models/operations/listaccountingbankfeedaccountsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchAccountingBankfeedaccount

Updates the AccountingBankfeedaccount identified by `id`. Provide the unified AccountingBankfeedaccount fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchAccountingBankfeedaccount" method="patch" path="/accounting/{connection_id}/bankfeedaccount/{id}" example="accounting_bankfeedaccount" -->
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

    res, err := s.Bankfeedaccount.PatchAccountingBankfeedaccount(ctx, operations.PatchAccountingBankfeedaccountRequest{
        AccountingBankfeedaccount: shared.AccountingBankfeedaccount{
            AccountNumber: unifiedgosdk.Pointer("69722811"),
            AccountNumberLast4: unifiedgosdk.Pointer("2811"),
            AccountType: shared.AccountTypeLoan.ToPointer(),
            Balance: unifiedgosdk.Pointer[float64](49437.0),
            BankName: unifiedgosdk.Pointer("Wells Fargo"),
            CreatedAt: types.MustNewTimeFromString("2022-10-31T16:42:19.277Z"),
            Currency: unifiedgosdk.Pointer("AUD"),
            FeedStartAt: types.MustNewTimeFromString("2022-10-31T16:42:19.277Z"),
            ID: unifiedgosdk.Pointer("742e1bf6-14c5-4df5-b518-7133a98aef30"),
            Metadata: []shared.AccountingMetadata{},
            Name: unifiedgosdk.Pointer("Kirlin - Rowe Checking"),
            RoutingNumber: unifiedgosdk.Pointer("104153154"),
            Status: shared.AccountingBankfeedaccountStatusActive.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-05-18T08:48:01.261Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AccountingBankfeedaccount != nil {
        switch res.AccountingBankfeedaccount.Mapped.Type {
            case shared.AccountingBankfeedaccountMappedTypeMapOfAny:
                // res.AccountingBankfeedaccount.Mapped.MapOfAny is populated
            case shared.AccountingBankfeedaccountMappedTypeStr:
                // res.AccountingBankfeedaccount.Mapped.Str is populated
            case shared.AccountingBankfeedaccountMappedTypeNumber:
                // res.AccountingBankfeedaccount.Mapped.Number is populated
            case shared.AccountingBankfeedaccountMappedTypeBoolean:
                // res.AccountingBankfeedaccount.Mapped.Boolean is populated
            case shared.AccountingBankfeedaccountMappedTypeArrayOfAccountingBankfeedaccount5:
                // res.AccountingBankfeedaccount.Mapped.ArrayOfAccountingBankfeedaccount5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                                | Type                                                                                                                     | Required                                                                                                                 | Description                                                                                                              |
| ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                                    | :heavy_check_mark:                                                                                                       | The context to use for the request.                                                                                      |
| `request`                                                                                                                | [operations.PatchAccountingBankfeedaccountRequest](../../pkg/models/operations/patchaccountingbankfeedaccountrequest.md) | :heavy_check_mark:                                                                                                       | The request object to use for the request.                                                                               |
| `opts`                                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                                             | :heavy_minus_sign:                                                                                                       | The options for this request.                                                                                            |

### Response

**[*operations.PatchAccountingBankfeedaccountResponse](../../pkg/models/operations/patchaccountingbankfeedaccountresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveAccountingBankfeedaccount

Deletes the AccountingBankfeedaccount identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeAccountingBankfeedaccount" method="delete" path="/accounting/{connection_id}/bankfeedaccount/{id}" -->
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

    res, err := s.Bankfeedaccount.RemoveAccountingBankfeedaccount(ctx, operations.RemoveAccountingBankfeedaccountRequest{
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

| Parameter                                                                                                                  | Type                                                                                                                       | Required                                                                                                                   | Description                                                                                                                |
| -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                                      | :heavy_check_mark:                                                                                                         | The context to use for the request.                                                                                        |
| `request`                                                                                                                  | [operations.RemoveAccountingBankfeedaccountRequest](../../pkg/models/operations/removeaccountingbankfeedaccountrequest.md) | :heavy_check_mark:                                                                                                         | The request object to use for the request.                                                                                 |
| `opts`                                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                                               | :heavy_minus_sign:                                                                                                         | The options for this request.                                                                                              |

### Response

**[*operations.RemoveAccountingBankfeedaccountResponse](../../pkg/models/operations/removeaccountingbankfeedaccountresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateAccountingBankfeedaccount

Updates the AccountingBankfeedaccount identified by `id`. Provide the unified AccountingBankfeedaccount fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateAccountingBankfeedaccount" method="put" path="/accounting/{connection_id}/bankfeedaccount/{id}" example="accounting_bankfeedaccount" -->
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

    res, err := s.Bankfeedaccount.UpdateAccountingBankfeedaccount(ctx, operations.UpdateAccountingBankfeedaccountRequest{
        AccountingBankfeedaccount: shared.AccountingBankfeedaccount{
            AccountNumber: unifiedgosdk.Pointer("69722811"),
            AccountNumberLast4: unifiedgosdk.Pointer("2811"),
            AccountType: shared.AccountTypeLoan.ToPointer(),
            Balance: unifiedgosdk.Pointer[float64](49437.0),
            BankName: unifiedgosdk.Pointer("Wells Fargo"),
            CreatedAt: types.MustNewTimeFromString("2022-10-31T16:42:19.277Z"),
            Currency: unifiedgosdk.Pointer("AUD"),
            FeedStartAt: types.MustNewTimeFromString("2022-10-31T16:42:19.277Z"),
            ID: unifiedgosdk.Pointer("742e1bf6-14c5-4df5-b518-7133a98aef30"),
            Metadata: []shared.AccountingMetadata{},
            Name: unifiedgosdk.Pointer("Kirlin - Rowe Checking"),
            RoutingNumber: unifiedgosdk.Pointer("104153154"),
            Status: shared.AccountingBankfeedaccountStatusActive.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-05-18T08:48:01.261Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AccountingBankfeedaccount != nil {
        switch res.AccountingBankfeedaccount.Mapped.Type {
            case shared.AccountingBankfeedaccountMappedTypeMapOfAny:
                // res.AccountingBankfeedaccount.Mapped.MapOfAny is populated
            case shared.AccountingBankfeedaccountMappedTypeStr:
                // res.AccountingBankfeedaccount.Mapped.Str is populated
            case shared.AccountingBankfeedaccountMappedTypeNumber:
                // res.AccountingBankfeedaccount.Mapped.Number is populated
            case shared.AccountingBankfeedaccountMappedTypeBoolean:
                // res.AccountingBankfeedaccount.Mapped.Boolean is populated
            case shared.AccountingBankfeedaccountMappedTypeArrayOfAccountingBankfeedaccount5:
                // res.AccountingBankfeedaccount.Mapped.ArrayOfAccountingBankfeedaccount5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                                  | Type                                                                                                                       | Required                                                                                                                   | Description                                                                                                                |
| -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                                      | :heavy_check_mark:                                                                                                         | The context to use for the request.                                                                                        |
| `request`                                                                                                                  | [operations.UpdateAccountingBankfeedaccountRequest](../../pkg/models/operations/updateaccountingbankfeedaccountrequest.md) | :heavy_check_mark:                                                                                                         | The request object to use for the request.                                                                                 |
| `opts`                                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                                               | :heavy_minus_sign:                                                                                                         | The options for this request.                                                                                              |

### Response

**[*operations.UpdateAccountingBankfeedaccountResponse](../../pkg/models/operations/updateaccountingbankfeedaccountresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |