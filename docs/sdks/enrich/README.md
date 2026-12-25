# Enrich

## Overview

### Available Operations

* [ListEnrichCompanies](#listenrichcompanies) - Retrieve enrichment information for a company
* [ListEnrichLocations](#listenrichlocations) - Retrieve geocoding information for a location
* [ListEnrichPeople](#listenrichpeople) - Retrieve enrichment information for a person
* [SearchEnrichCompanies](#searchenrichcompanies) - Search for companies
* [SearchEnrichPeople](#searchenrichpeople) - Search for people

## ListEnrichCompanies

Retrieve enrichment information for a company

### Example Usage

<!-- UsageSnippet language="go" operationID="listEnrichCompanies" method="get" path="/enrich/{connection_id}/company" -->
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

    res, err := s.Enrich.ListEnrichCompanies(ctx, operations.ListEnrichCompaniesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.EnrichCompany != nil {
        switch res.EnrichCompany.Mapped.Type {
            case shared.EnrichCompanyMappedTypeMapOfAny:
                // res.EnrichCompany.Mapped.MapOfAny is populated
            case shared.EnrichCompanyMappedTypeStr:
                // res.EnrichCompany.Mapped.Str is populated
            case shared.EnrichCompanyMappedTypeNumber:
                // res.EnrichCompany.Mapped.Number is populated
            case shared.EnrichCompanyMappedTypeBoolean:
                // res.EnrichCompany.Mapped.Boolean is populated
            case shared.EnrichCompanyMappedTypeArrayOfEnrichCompany5:
                // res.EnrichCompany.Mapped.ArrayOfEnrichCompany5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.ListEnrichCompaniesRequest](../../pkg/models/operations/listenrichcompaniesrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.ListEnrichCompaniesResponse](../../pkg/models/operations/listenrichcompaniesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListEnrichLocations

Forward geocoding: give an address as one line of text, or its parts. Reverse geocoding: give a latitude and longitude. Returns the best match.

### Example Usage

<!-- UsageSnippet language="go" operationID="listEnrichLocations" method="get" path="/enrich/{connection_id}/location" -->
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

    res, err := s.Enrich.ListEnrichLocations(ctx, operations.ListEnrichLocationsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.EnrichLocation != nil {
        switch res.EnrichLocation.Mapped.Type {
            case shared.EnrichLocationMappedTypeMapOfAny:
                // res.EnrichLocation.Mapped.MapOfAny is populated
            case shared.EnrichLocationMappedTypeStr:
                // res.EnrichLocation.Mapped.Str is populated
            case shared.EnrichLocationMappedTypeNumber:
                // res.EnrichLocation.Mapped.Number is populated
            case shared.EnrichLocationMappedTypeBoolean:
                // res.EnrichLocation.Mapped.Boolean is populated
            case shared.EnrichLocationMappedTypeArrayOfEnrichLocation5:
                // res.EnrichLocation.Mapped.ArrayOfEnrichLocation5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.ListEnrichLocationsRequest](../../pkg/models/operations/listenrichlocationsrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.ListEnrichLocationsResponse](../../pkg/models/operations/listenrichlocationsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListEnrichPeople

Retrieve enrichment information for a person

### Example Usage

<!-- UsageSnippet language="go" operationID="listEnrichPeople" method="get" path="/enrich/{connection_id}/person" -->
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

    res, err := s.Enrich.ListEnrichPeople(ctx, operations.ListEnrichPeopleRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.EnrichPerson != nil {
        switch res.EnrichPerson.Mapped.Type {
            case shared.EnrichPersonMappedTypeMapOfAny:
                // res.EnrichPerson.Mapped.MapOfAny is populated
            case shared.EnrichPersonMappedTypeStr:
                // res.EnrichPerson.Mapped.Str is populated
            case shared.EnrichPersonMappedTypeNumber:
                // res.EnrichPerson.Mapped.Number is populated
            case shared.EnrichPersonMappedTypeBoolean:
                // res.EnrichPerson.Mapped.Boolean is populated
            case shared.EnrichPersonMappedTypeArrayOfEnrichPerson5:
                // res.EnrichPerson.Mapped.ArrayOfEnrichPerson5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.ListEnrichPeopleRequest](../../pkg/models/operations/listenrichpeoplerequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.ListEnrichPeopleResponse](../../pkg/models/operations/listenrichpeopleresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## SearchEnrichCompanies

Returns the companies matching the search parameters. Search results may hold fewer fields than a lookup; enrich a result by its domain for the rest.

### Example Usage

<!-- UsageSnippet language="go" operationID="searchEnrichCompanies" method="get" path="/enrich/{connection_id}/company/search" -->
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

    res, err := s.Enrich.SearchEnrichCompanies(ctx, operations.SearchEnrichCompaniesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.EnrichCompanies != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.SearchEnrichCompaniesRequest](../../pkg/models/operations/searchenrichcompaniesrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.SearchEnrichCompaniesResponse](../../pkg/models/operations/searchenrichcompaniesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## SearchEnrichPeople

Returns the people matching the search parameters. Search results may hold fewer fields than a lookup; enrich a result by its id for the rest.

### Example Usage

<!-- UsageSnippet language="go" operationID="searchEnrichPeople" method="get" path="/enrich/{connection_id}/person/search" -->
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

    res, err := s.Enrich.SearchEnrichPeople(ctx, operations.SearchEnrichPeopleRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.EnrichPersons != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.SearchEnrichPeopleRequest](../../pkg/models/operations/searchenrichpeoplerequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.SearchEnrichPeopleResponse](../../pkg/models/operations/searchenrichpeopleresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |