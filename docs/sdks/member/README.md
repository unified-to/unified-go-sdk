# Member

## Overview

### Available Operations

* [CreateMartechMember](#createmartechmember) - Create a member
* [GetClubsMember](#getclubsmember) - Retrieve a member
* [GetMartechMember](#getmartechmember) - Retrieve a member
* [ListClubsMembers](#listclubsmembers) - List all members
* [ListMartechMembers](#listmartechmembers) - List all members
* [PatchMartechMember](#patchmartechmember) - Update a member
* [RemoveMartechMember](#removemartechmember) - Remove a member
* [UpdateMartechMember](#updatemartechmember) - Update a member

## CreateMartechMember

Creates a MarketingMember. Provide the unified MarketingMember fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created MarketingMember.

### Example Usage

<!-- UsageSnippet language="go" operationID="createMartechMember" method="post" path="/martech/{connection_id}/member" example="martech_member" -->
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

    res, err := s.Member.CreateMartechMember(ctx, operations.CreateMartechMemberRequest{
        MarketingMember: shared.MarketingMember{
            Company: unifiedgosdk.Pointer("Abernathy - Carter"),
            CreatedAt: types.MustNewTimeFromString("2022-04-15T15:32:38.496Z"),
            Emails: []shared.MarketingEmail{
                shared.MarketingEmail{
                    Email: "jeremy.franecki@hotmail.com",
                    Type: shared.MarketingEmailTypeHome.ToPointer(),
                },
            },
            FirstName: unifiedgosdk.Pointer("Jeremy"),
            ID: unifiedgosdk.Pointer("6918caec-f18d-4d25-8249-f93b802b90fc"),
            LastName: unifiedgosdk.Pointer("Franecki"),
            Metadata: []shared.MarketingMetadata{},
            Name: unifiedgosdk.Pointer("Jeremy Franecki"),
            Status: shared.MarketingMemberStatusUnsubscribed.ToPointer(),
            Tags: []string{
                "deleniti",
                "subvenio",
            },
            UpdatedAt: types.MustNewTimeFromString("2025-08-24T06:46:31.385Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.MarketingMember != nil {
        switch res.MarketingMember.Mapped.Type {
            case shared.MarketingMemberMappedTypeMapOfAny:
                // res.MarketingMember.Mapped.MapOfAny is populated
            case shared.MarketingMemberMappedTypeStr:
                // res.MarketingMember.Mapped.Str is populated
            case shared.MarketingMemberMappedTypeNumber:
                // res.MarketingMember.Mapped.Number is populated
            case shared.MarketingMemberMappedTypeBoolean:
                // res.MarketingMember.Mapped.Boolean is populated
            case shared.MarketingMemberMappedTypeArrayOfMarketingMember5:
                // res.MarketingMember.Mapped.ArrayOfMarketingMember5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.CreateMartechMemberRequest](../../pkg/models/operations/createmartechmemberrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.CreateMartechMemberResponse](../../pkg/models/operations/createmartechmemberresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetClubsMember

Retrieves a single ClubsMember by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getClubsMember" method="get" path="/clubs/{connection_id}/member/{id}" -->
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

    res, err := s.Member.GetClubsMember(ctx, operations.GetClubsMemberRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ClubsMember != nil {
        switch res.ClubsMember.Mapped.Type {
            case shared.ClubsMemberMappedTypeMapOfAny:
                // res.ClubsMember.Mapped.MapOfAny is populated
            case shared.ClubsMemberMappedTypeStr:
                // res.ClubsMember.Mapped.Str is populated
            case shared.ClubsMemberMappedTypeNumber:
                // res.ClubsMember.Mapped.Number is populated
            case shared.ClubsMemberMappedTypeBoolean:
                // res.ClubsMember.Mapped.Boolean is populated
            case shared.ClubsMemberMappedTypeArrayOfClubsMember5:
                // res.ClubsMember.Mapped.ArrayOfClubsMember5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.GetClubsMemberRequest](../../pkg/models/operations/getclubsmemberrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.GetClubsMemberResponse](../../pkg/models/operations/getclubsmemberresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetMartechMember

Retrieves a single MarketingMember by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getMartechMember" method="get" path="/martech/{connection_id}/member/{id}" -->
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

    res, err := s.Member.GetMartechMember(ctx, operations.GetMartechMemberRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.MarketingMember != nil {
        switch res.MarketingMember.Mapped.Type {
            case shared.MarketingMemberMappedTypeMapOfAny:
                // res.MarketingMember.Mapped.MapOfAny is populated
            case shared.MarketingMemberMappedTypeStr:
                // res.MarketingMember.Mapped.Str is populated
            case shared.MarketingMemberMappedTypeNumber:
                // res.MarketingMember.Mapped.Number is populated
            case shared.MarketingMemberMappedTypeBoolean:
                // res.MarketingMember.Mapped.Boolean is populated
            case shared.MarketingMemberMappedTypeArrayOfMarketingMember5:
                // res.MarketingMember.Mapped.ArrayOfMarketingMember5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.GetMartechMemberRequest](../../pkg/models/operations/getmartechmemberrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.GetMartechMemberResponse](../../pkg/models/operations/getmartechmemberresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListClubsMembers

Returns a list of ClubsMembers. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listClubsMembers" method="get" path="/clubs/{connection_id}/member" -->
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

    res, err := s.Member.ListClubsMembers(ctx, operations.ListClubsMembersRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ClubsMembers != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.ListClubsMembersRequest](../../pkg/models/operations/listclubsmembersrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.ListClubsMembersResponse](../../pkg/models/operations/listclubsmembersresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListMartechMembers

Returns a list of MarketingMembers. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listMartechMembers" method="get" path="/martech/{connection_id}/member" -->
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

    res, err := s.Member.ListMartechMembers(ctx, operations.ListMartechMembersRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.MarketingMembers != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.ListMartechMembersRequest](../../pkg/models/operations/listmartechmembersrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.ListMartechMembersResponse](../../pkg/models/operations/listmartechmembersresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchMartechMember

Updates the MarketingMember identified by `id`. Provide the unified MarketingMember fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchMartechMember" method="patch" path="/martech/{connection_id}/member/{id}" example="martech_member" -->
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

    res, err := s.Member.PatchMartechMember(ctx, operations.PatchMartechMemberRequest{
        MarketingMember: shared.MarketingMember{
            Company: unifiedgosdk.Pointer("Abernathy - Carter"),
            CreatedAt: types.MustNewTimeFromString("2022-04-15T15:32:38.496Z"),
            Emails: []shared.MarketingEmail{
                shared.MarketingEmail{
                    Email: "jeremy.franecki@hotmail.com",
                    Type: shared.MarketingEmailTypeHome.ToPointer(),
                },
            },
            FirstName: unifiedgosdk.Pointer("Jeremy"),
            ID: unifiedgosdk.Pointer("082f6032-aa7e-415e-b9ab-721fde47cbc3"),
            LastName: unifiedgosdk.Pointer("Franecki"),
            Metadata: []shared.MarketingMetadata{},
            Name: unifiedgosdk.Pointer("Jeremy Franecki"),
            Status: shared.MarketingMemberStatusUnsubscribed.ToPointer(),
            Tags: []string{
                "deleniti",
                "subvenio",
            },
            UpdatedAt: types.MustNewTimeFromString("2025-08-24T06:46:31.391Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.MarketingMember != nil {
        switch res.MarketingMember.Mapped.Type {
            case shared.MarketingMemberMappedTypeMapOfAny:
                // res.MarketingMember.Mapped.MapOfAny is populated
            case shared.MarketingMemberMappedTypeStr:
                // res.MarketingMember.Mapped.Str is populated
            case shared.MarketingMemberMappedTypeNumber:
                // res.MarketingMember.Mapped.Number is populated
            case shared.MarketingMemberMappedTypeBoolean:
                // res.MarketingMember.Mapped.Boolean is populated
            case shared.MarketingMemberMappedTypeArrayOfMarketingMember5:
                // res.MarketingMember.Mapped.ArrayOfMarketingMember5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.PatchMartechMemberRequest](../../pkg/models/operations/patchmartechmemberrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.PatchMartechMemberResponse](../../pkg/models/operations/patchmartechmemberresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveMartechMember

Deletes the MarketingMember identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeMartechMember" method="delete" path="/martech/{connection_id}/member/{id}" -->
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

    res, err := s.Member.RemoveMartechMember(ctx, operations.RemoveMartechMemberRequest{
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

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.RemoveMartechMemberRequest](../../pkg/models/operations/removemartechmemberrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.RemoveMartechMemberResponse](../../pkg/models/operations/removemartechmemberresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateMartechMember

Updates the MarketingMember identified by `id`. Provide the unified MarketingMember fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateMartechMember" method="put" path="/martech/{connection_id}/member/{id}" example="martech_member" -->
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

    res, err := s.Member.UpdateMartechMember(ctx, operations.UpdateMartechMemberRequest{
        MarketingMember: shared.MarketingMember{
            Company: unifiedgosdk.Pointer("Abernathy - Carter"),
            CreatedAt: types.MustNewTimeFromString("2022-04-15T15:32:38.496Z"),
            Emails: []shared.MarketingEmail{
                shared.MarketingEmail{
                    Email: "jeremy.franecki@hotmail.com",
                    Type: shared.MarketingEmailTypeHome.ToPointer(),
                },
            },
            FirstName: unifiedgosdk.Pointer("Jeremy"),
            ID: unifiedgosdk.Pointer("082f6032-aa7e-415e-b9ab-721fde47cbc3"),
            LastName: unifiedgosdk.Pointer("Franecki"),
            Metadata: []shared.MarketingMetadata{},
            Name: unifiedgosdk.Pointer("Jeremy Franecki"),
            Status: shared.MarketingMemberStatusUnsubscribed.ToPointer(),
            Tags: []string{
                "deleniti",
                "subvenio",
            },
            UpdatedAt: types.MustNewTimeFromString("2025-08-24T06:46:31.391Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.MarketingMember != nil {
        switch res.MarketingMember.Mapped.Type {
            case shared.MarketingMemberMappedTypeMapOfAny:
                // res.MarketingMember.Mapped.MapOfAny is populated
            case shared.MarketingMemberMappedTypeStr:
                // res.MarketingMember.Mapped.Str is populated
            case shared.MarketingMemberMappedTypeNumber:
                // res.MarketingMember.Mapped.Number is populated
            case shared.MarketingMemberMappedTypeBoolean:
                // res.MarketingMember.Mapped.Boolean is populated
            case shared.MarketingMemberMappedTypeArrayOfMarketingMember5:
                // res.MarketingMember.Mapped.ArrayOfMarketingMember5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.UpdateMartechMemberRequest](../../pkg/models/operations/updatemartechmemberrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.UpdateMartechMemberResponse](../../pkg/models/operations/updatemartechmemberresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |