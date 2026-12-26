# Account

## Overview

### Available Operations

* [CreateAccountingAccount](#createaccountingaccount) - Create an account
* [GetAccountingAccount](#getaccountingaccount) - Retrieve an account
* [ListAccountingAccounts](#listaccountingaccounts) - List all accounts
* [PatchAccountingAccount](#patchaccountingaccount) - Update an account
* [RemoveAccountingAccount](#removeaccountingaccount) - Remove an account
* [UpdateAccountingAccount](#updateaccountingaccount) - Update an account

## CreateAccountingAccount

Creates a AccountingAccount. Provide the unified AccountingAccount fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AccountingAccount.

### Example Usage

<!-- UsageSnippet language="go" operationID="createAccountingAccount" method="post" path="/accounting/{connection_id}/account" example="accounting_account" -->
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

    res, err := s.Account.CreateAccountingAccount(ctx, operations.CreateAccountingAccountRequest{
        AccountingAccount: shared.AccountingAccount{
            Balance: unifiedgosdk.Pointer[float64](12092.0),
            CreatedAt: types.MustNewTimeFromString("2022-07-03T17:57:07.391Z"),
            Currency: unifiedgosdk.Pointer("CAD"),
            CustomerDefinedCode: unifiedgosdk.Pointer("6170"),
            Description: unifiedgosdk.Pointer("Comedo vilitas harum cupiditate animus quo iste."),
            ID: unifiedgosdk.Pointer("9e54d191-652e-4a95-9463-c6c6e23cf30d"),
            IsPayable: unifiedgosdk.Pointer(false),
            Metadata: []shared.AccountingMetadata{},
            Name: unifiedgosdk.Pointer("Savings Account"),
            Status: shared.StatusArchived.ToPointer(),
            Taxonomy: []shared.AccountingAccountTaxonomy{
                shared.AccountingAccountTaxonomy{
                    OriginalType: unifiedgosdk.Pointer("peccatus"),
                    Type: shared.AccountingAccountTaxonomyTypeSubgroup,
                    Value: "vesper",
                },
            },
            Type: shared.TypeAccountsReceivable.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2023-08-23T15:36:13.964Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AccountingAccount != nil {
        switch res.AccountingAccount.Mapped.Type {
            case shared.MappedTypeMapOfAny:
                // res.AccountingAccount.Mapped.MapOfAny is populated
            case shared.MappedTypeStr:
                // res.AccountingAccount.Mapped.Str is populated
            case shared.MappedTypeNumber:
                // res.AccountingAccount.Mapped.Number is populated
            case shared.MappedTypeBoolean:
                // res.AccountingAccount.Mapped.Boolean is populated
            case shared.MappedTypeArrayOf5:
                // res.AccountingAccount.Mapped.ArrayOf5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                      | :heavy_check_mark:                                                                                         | The context to use for the request.                                                                        |
| `request`                                                                                                  | [operations.CreateAccountingAccountRequest](../../pkg/models/operations/createaccountingaccountrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.CreateAccountingAccountResponse](../../pkg/models/operations/createaccountingaccountresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetAccountingAccount

Retrieves a single AccountingAccount by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getAccountingAccount" method="get" path="/accounting/{connection_id}/account/{id}" -->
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

    res, err := s.Account.GetAccountingAccount(ctx, operations.GetAccountingAccountRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AccountingAccount != nil {
        switch res.AccountingAccount.Mapped.Type {
            case shared.MappedTypeMapOfAny:
                // res.AccountingAccount.Mapped.MapOfAny is populated
            case shared.MappedTypeStr:
                // res.AccountingAccount.Mapped.Str is populated
            case shared.MappedTypeNumber:
                // res.AccountingAccount.Mapped.Number is populated
            case shared.MappedTypeBoolean:
                // res.AccountingAccount.Mapped.Boolean is populated
            case shared.MappedTypeArrayOf5:
                // res.AccountingAccount.Mapped.ArrayOf5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.GetAccountingAccountRequest](../../pkg/models/operations/getaccountingaccountrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.GetAccountingAccountResponse](../../pkg/models/operations/getaccountingaccountresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListAccountingAccounts

Returns a list of AccountingAccounts. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listAccountingAccounts" method="get" path="/accounting/{connection_id}/account" -->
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

    res, err := s.Account.ListAccountingAccounts(ctx, operations.ListAccountingAccountsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AccountingAccounts != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.ListAccountingAccountsRequest](../../pkg/models/operations/listaccountingaccountsrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.ListAccountingAccountsResponse](../../pkg/models/operations/listaccountingaccountsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchAccountingAccount

Updates the AccountingAccount identified by `id`. Provide the unified AccountingAccount fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchAccountingAccount" method="patch" path="/accounting/{connection_id}/account/{id}" example="accounting_account" -->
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

    res, err := s.Account.PatchAccountingAccount(ctx, operations.PatchAccountingAccountRequest{
        AccountingAccount: shared.AccountingAccount{
            Balance: unifiedgosdk.Pointer[float64](12092.0),
            CreatedAt: types.MustNewTimeFromString("2022-07-03T17:57:07.391Z"),
            Currency: unifiedgosdk.Pointer("CAD"),
            CustomerDefinedCode: unifiedgosdk.Pointer("6170"),
            Description: unifiedgosdk.Pointer("Comedo vilitas harum cupiditate animus quo iste."),
            ID: unifiedgosdk.Pointer("c02ab103-3321-4a6c-951f-b1fe29c74ca1"),
            IsPayable: unifiedgosdk.Pointer(false),
            Metadata: []shared.AccountingMetadata{},
            Name: unifiedgosdk.Pointer("Savings Account"),
            Status: shared.StatusArchived.ToPointer(),
            Taxonomy: []shared.AccountingAccountTaxonomy{
                shared.AccountingAccountTaxonomy{
                    OriginalType: unifiedgosdk.Pointer("peccatus"),
                    Type: shared.AccountingAccountTaxonomyTypeSubgroup,
                    Value: "vesper",
                },
            },
            Type: shared.TypeAccountsReceivable.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2023-08-23T15:36:13.966Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AccountingAccount != nil {
        switch res.AccountingAccount.Mapped.Type {
            case shared.MappedTypeMapOfAny:
                // res.AccountingAccount.Mapped.MapOfAny is populated
            case shared.MappedTypeStr:
                // res.AccountingAccount.Mapped.Str is populated
            case shared.MappedTypeNumber:
                // res.AccountingAccount.Mapped.Number is populated
            case shared.MappedTypeBoolean:
                // res.AccountingAccount.Mapped.Boolean is populated
            case shared.MappedTypeArrayOf5:
                // res.AccountingAccount.Mapped.ArrayOf5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.PatchAccountingAccountRequest](../../pkg/models/operations/patchaccountingaccountrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.PatchAccountingAccountResponse](../../pkg/models/operations/patchaccountingaccountresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveAccountingAccount

Deletes the AccountingAccount identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeAccountingAccount" method="delete" path="/accounting/{connection_id}/account/{id}" -->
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

    res, err := s.Account.RemoveAccountingAccount(ctx, operations.RemoveAccountingAccountRequest{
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
| `request`                                                                                                  | [operations.RemoveAccountingAccountRequest](../../pkg/models/operations/removeaccountingaccountrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.RemoveAccountingAccountResponse](../../pkg/models/operations/removeaccountingaccountresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateAccountingAccount

Updates the AccountingAccount identified by `id`. Provide the unified AccountingAccount fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateAccountingAccount" method="put" path="/accounting/{connection_id}/account/{id}" example="accounting_account" -->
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

    res, err := s.Account.UpdateAccountingAccount(ctx, operations.UpdateAccountingAccountRequest{
        AccountingAccount: shared.AccountingAccount{
            Balance: unifiedgosdk.Pointer[float64](12092.0),
            CreatedAt: types.MustNewTimeFromString("2022-07-03T17:57:07.391Z"),
            Currency: unifiedgosdk.Pointer("CAD"),
            CustomerDefinedCode: unifiedgosdk.Pointer("6170"),
            Description: unifiedgosdk.Pointer("Comedo vilitas harum cupiditate animus quo iste."),
            ID: unifiedgosdk.Pointer("c02ab103-3321-4a6c-951f-b1fe29c74ca1"),
            IsPayable: unifiedgosdk.Pointer(false),
            Metadata: []shared.AccountingMetadata{},
            Name: unifiedgosdk.Pointer("Savings Account"),
            Status: shared.StatusArchived.ToPointer(),
            Taxonomy: []shared.AccountingAccountTaxonomy{
                shared.AccountingAccountTaxonomy{
                    OriginalType: unifiedgosdk.Pointer("peccatus"),
                    Type: shared.AccountingAccountTaxonomyTypeSubgroup,
                    Value: "vesper",
                },
            },
            Type: shared.TypeAccountsReceivable.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2023-08-23T15:36:13.966Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AccountingAccount != nil {
        switch res.AccountingAccount.Mapped.Type {
            case shared.MappedTypeMapOfAny:
                // res.AccountingAccount.Mapped.MapOfAny is populated
            case shared.MappedTypeStr:
                // res.AccountingAccount.Mapped.Str is populated
            case shared.MappedTypeNumber:
                // res.AccountingAccount.Mapped.Number is populated
            case shared.MappedTypeBoolean:
                // res.AccountingAccount.Mapped.Boolean is populated
            case shared.MappedTypeArrayOf5:
                // res.AccountingAccount.Mapped.ArrayOf5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                      | :heavy_check_mark:                                                                                         | The context to use for the request.                                                                        |
| `request`                                                                                                  | [operations.UpdateAccountingAccountRequest](../../pkg/models/operations/updateaccountingaccountrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.UpdateAccountingAccountResponse](../../pkg/models/operations/updateaccountingaccountresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |