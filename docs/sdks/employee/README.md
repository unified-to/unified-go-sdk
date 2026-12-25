# Employee

## Overview

### Available Operations

* [CreateHrisEmployee](#createhrisemployee) - Create an employee
* [GetHrisEmployee](#gethrisemployee) - Retrieve an employee
* [ListHrisEmployees](#listhrisemployees) - List all employees
* [PatchHrisEmployee](#patchhrisemployee) - Update an employee
* [RemoveHrisEmployee](#removehrisemployee) - Remove an employee
* [UpdateHrisEmployee](#updatehrisemployee) - Update an employee

## CreateHrisEmployee

Creates a HrisEmployee. Provide the unified HrisEmployee fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created HrisEmployee.

### Example Usage

<!-- UsageSnippet language="go" operationID="createHrisEmployee" method="post" path="/hris/{connection_id}/employee" example="hris_employee" -->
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

    res, err := s.Employee.CreateHrisEmployee(ctx, operations.CreateHrisEmployeeRequest{
        HrisEmployee: shared.HrisEmployee{
            Address: &shared.PropertyHrisEmployeeAddress{
                Address1: unifiedgosdk.Pointer("1636 Anissa Circle"),
                Address2: unifiedgosdk.Pointer("Suite 844"),
                City: unifiedgosdk.Pointer("North Breanneberg"),
                CountryCode: unifiedgosdk.Pointer("US"),
                PostalCode: unifiedgosdk.Pointer("18978"),
                Region: unifiedgosdk.Pointer("South Dakota"),
                RegionCode: unifiedgosdk.Pointer("MN"),
            },
            Bio: unifiedgosdk.Pointer("sushi devotee, singer"),
            Compensation: []shared.HrisCompensation{
                shared.HrisCompensation{
                    Amount: unifiedgosdk.Pointer[float64](139000.0),
                    Currency: unifiedgosdk.Pointer("USD"),
                    Frequency: shared.HrisCompensationFrequencyYear.ToPointer(),
                    Notes: unifiedgosdk.Pointer("Soleo."),
                    StartAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
                    Type: shared.HrisCompensationTypeHourly.ToPointer(),
                },
            },
            CreatedAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            DateOfBirth: types.MustNewTimeFromString("1989-02-27"),
            Emails: []shared.HrisEmail{
                shared.HrisEmail{
                    Email: "milo.padberg@known-petal.com",
                    Type: shared.HrisEmailTypeWork.ToPointer(),
                },
            },
            EmployeeNumber: unifiedgosdk.Pointer("3qaL1eiPnL"),
            EmploymentStatus: shared.EmploymentStatusActive.ToPointer(),
            EmploymentType: shared.HrisEmployeeEmploymentTypeIntern.ToPointer(),
            Ethnicity: unifiedgosdk.Pointer("Two or More Races"),
            FirstName: unifiedgosdk.Pointer("Milo"),
            FlsaStatus: shared.FlsaStatusNonExempt.ToPointer(),
            Gender: shared.HrisEmployeeGenderTrans.ToPointer(),
            HasMfa: unifiedgosdk.Pointer(false),
            HiredAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
            ID: unifiedgosdk.Pointer("97b50904-0093-4852-b858-3f58e58070ad"),
            ImageURL: unifiedgosdk.Pointer("https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/male/512/52.jpg"),
            IsI9Verified: unifiedgosdk.Pointer(false),
            JobLevel: unifiedgosdk.Pointer("Intermediate"),
            LanguageLocale: unifiedgosdk.Pointer("en"),
            LastName: unifiedgosdk.Pointer("Padberg"),
            Locations: []shared.HrisLocation{},
            MaritalStatus: shared.HrisEmployeeMaritalStatusSingle.ToPointer(),
            Metadata: []shared.HrisMetadata{
                shared.HrisMetadata{
                    ExtraData: unifiedgosdk.Pointer(shared.CreateHrisMetadataExtraDataMapOfAny(
                        map[string]any{
                            "display_name": "Custom Property",
                        },
                    )),
                    Format: shared.HrisMetadataFormatText.ToPointer(),
                    ID: unifiedgosdk.Pointer("8bd355fc-5a04-4de3-a4d6-feb462c48500"),
                    Namespace: unifiedgosdk.Pointer("custom"),
                    Slug: unifiedgosdk.Pointer("custom_property"),
                    Value: unifiedgosdk.Pointer(shared.CreateHrisMetadataValueStr(
                        "abundans",
                    )),
                },
            },
            Name: unifiedgosdk.Pointer("Milo Padberg"),
            PayFrequency: shared.PayFrequencyBiweekly.ToPointer(),
            Pronouns: unifiedgosdk.Pointer("he/him"),
            Relationships: []shared.HrisEmployeerelationship{},
            Salutation: unifiedgosdk.Pointer("Miss"),
            SeniorityStartedAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
            ServiceStartedAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
            Skills: []shared.HrisSkill{
                shared.HrisSkill{
                    Level: unifiedgosdk.Pointer("Advanced"),
                    Name: unifiedgosdk.Pointer("Customer Service"),
                },
            },
            SsnSin: unifiedgosdk.Pointer("755-85-7843"),
            StorageQuotaAllocated: unifiedgosdk.Pointer[float64](1546194.0),
            StorageQuotaAvailable: unifiedgosdk.Pointer[float64](4136055.0),
            StorageQuotaUsed: unifiedgosdk.Pointer[float64](993805.0),
            Telephones: []shared.HrisTelephone{
                shared.HrisTelephone{
                    Telephone: "(980) 337-0594",
                    Type: shared.HrisTelephoneTypeWork.ToPointer(),
                },
                shared.HrisTelephone{
                    Telephone: "(840) 216-6463",
                    Type: shared.HrisTelephoneTypeWork.ToPointer(),
                },
            },
            TimeoffDaysTotal: unifiedgosdk.Pointer[float64](17.0),
            TimeoffDaysUsed: unifiedgosdk.Pointer[float64](11.0),
            Timezone: unifiedgosdk.Pointer("America/Nome"),
            Title: unifiedgosdk.Pointer("Corporate Functionality Executive"),
            UpdatedAt: types.MustNewTimeFromString("2023-12-05T05:55:02.256Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.HrisEmployee != nil {
        switch res.HrisEmployee.Mapped.Type {
            case shared.HrisEmployeeMappedTypeMapOfAny:
                // res.HrisEmployee.Mapped.MapOfAny is populated
            case shared.HrisEmployeeMappedTypeStr:
                // res.HrisEmployee.Mapped.Str is populated
            case shared.HrisEmployeeMappedTypeNumber:
                // res.HrisEmployee.Mapped.Number is populated
            case shared.HrisEmployeeMappedTypeBoolean:
                // res.HrisEmployee.Mapped.Boolean is populated
            case shared.HrisEmployeeMappedTypeArrayOfHrisEmployee5:
                // res.HrisEmployee.Mapped.ArrayOfHrisEmployee5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.CreateHrisEmployeeRequest](../../pkg/models/operations/createhrisemployeerequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.CreateHrisEmployeeResponse](../../pkg/models/operations/createhrisemployeeresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetHrisEmployee

Retrieves a single HrisEmployee by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getHrisEmployee" method="get" path="/hris/{connection_id}/employee/{id}" -->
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

    res, err := s.Employee.GetHrisEmployee(ctx, operations.GetHrisEmployeeRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.HrisEmployee != nil {
        switch res.HrisEmployee.Mapped.Type {
            case shared.HrisEmployeeMappedTypeMapOfAny:
                // res.HrisEmployee.Mapped.MapOfAny is populated
            case shared.HrisEmployeeMappedTypeStr:
                // res.HrisEmployee.Mapped.Str is populated
            case shared.HrisEmployeeMappedTypeNumber:
                // res.HrisEmployee.Mapped.Number is populated
            case shared.HrisEmployeeMappedTypeBoolean:
                // res.HrisEmployee.Mapped.Boolean is populated
            case shared.HrisEmployeeMappedTypeArrayOfHrisEmployee5:
                // res.HrisEmployee.Mapped.ArrayOfHrisEmployee5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.GetHrisEmployeeRequest](../../pkg/models/operations/gethrisemployeerequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.GetHrisEmployeeResponse](../../pkg/models/operations/gethrisemployeeresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListHrisEmployees

Returns a list of HrisEmployees. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listHrisEmployees" method="get" path="/hris/{connection_id}/employee" -->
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

    res, err := s.Employee.ListHrisEmployees(ctx, operations.ListHrisEmployeesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.HrisEmployees != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.ListHrisEmployeesRequest](../../pkg/models/operations/listhrisemployeesrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.ListHrisEmployeesResponse](../../pkg/models/operations/listhrisemployeesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchHrisEmployee

Updates the HrisEmployee identified by `id`. Provide the unified HrisEmployee fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchHrisEmployee" method="patch" path="/hris/{connection_id}/employee/{id}" example="hris_employee" -->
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

    res, err := s.Employee.PatchHrisEmployee(ctx, operations.PatchHrisEmployeeRequest{
        HrisEmployee: shared.HrisEmployee{
            Address: &shared.PropertyHrisEmployeeAddress{
                Address1: unifiedgosdk.Pointer("1636 Anissa Circle"),
                Address2: unifiedgosdk.Pointer("Suite 844"),
                City: unifiedgosdk.Pointer("North Breanneberg"),
                CountryCode: unifiedgosdk.Pointer("US"),
                PostalCode: unifiedgosdk.Pointer("18978"),
                Region: unifiedgosdk.Pointer("South Dakota"),
                RegionCode: unifiedgosdk.Pointer("MN"),
            },
            Bio: unifiedgosdk.Pointer("sushi devotee, singer"),
            Compensation: []shared.HrisCompensation{
                shared.HrisCompensation{
                    Amount: unifiedgosdk.Pointer[float64](139000.0),
                    Currency: unifiedgosdk.Pointer("USD"),
                    Frequency: shared.HrisCompensationFrequencyYear.ToPointer(),
                    Notes: unifiedgosdk.Pointer("Soleo."),
                    StartAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
                    Type: shared.HrisCompensationTypeHourly.ToPointer(),
                },
            },
            CreatedAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            DateOfBirth: types.MustNewTimeFromString("1989-02-27"),
            Emails: []shared.HrisEmail{
                shared.HrisEmail{
                    Email: "milo.padberg@known-petal.com",
                    Type: shared.HrisEmailTypeWork.ToPointer(),
                },
            },
            EmployeeNumber: unifiedgosdk.Pointer("3qaL1eiPnL"),
            EmploymentStatus: shared.EmploymentStatusActive.ToPointer(),
            EmploymentType: shared.HrisEmployeeEmploymentTypeIntern.ToPointer(),
            Ethnicity: unifiedgosdk.Pointer("Two or More Races"),
            FirstName: unifiedgosdk.Pointer("Milo"),
            FlsaStatus: shared.FlsaStatusNonExempt.ToPointer(),
            Gender: shared.HrisEmployeeGenderTrans.ToPointer(),
            HasMfa: unifiedgosdk.Pointer(false),
            HiredAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
            ID: unifiedgosdk.Pointer("c0404038-43f7-496d-b70c-cf1cea93e118"),
            ImageURL: unifiedgosdk.Pointer("https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/male/512/52.jpg"),
            IsI9Verified: unifiedgosdk.Pointer(false),
            JobLevel: unifiedgosdk.Pointer("Intermediate"),
            LanguageLocale: unifiedgosdk.Pointer("en"),
            LastName: unifiedgosdk.Pointer("Padberg"),
            Locations: []shared.HrisLocation{},
            MaritalStatus: shared.HrisEmployeeMaritalStatusSingle.ToPointer(),
            Metadata: []shared.HrisMetadata{
                shared.HrisMetadata{
                    ExtraData: unifiedgosdk.Pointer(shared.CreateHrisMetadataExtraDataMapOfAny(
                        map[string]any{
                            "display_name": "Custom Property",
                        },
                    )),
                    Format: shared.HrisMetadataFormatText.ToPointer(),
                    ID: unifiedgosdk.Pointer("16465575-4d38-49a2-80c4-49c011fe8f0c"),
                    Namespace: unifiedgosdk.Pointer("custom"),
                    Slug: unifiedgosdk.Pointer("custom_property"),
                    Value: unifiedgosdk.Pointer(shared.CreateHrisMetadataValueStr(
                        "abundans",
                    )),
                },
            },
            Name: unifiedgosdk.Pointer("Milo Padberg"),
            PayFrequency: shared.PayFrequencyBiweekly.ToPointer(),
            Pronouns: unifiedgosdk.Pointer("he/him"),
            Relationships: []shared.HrisEmployeerelationship{},
            Salutation: unifiedgosdk.Pointer("Miss"),
            SeniorityStartedAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
            ServiceStartedAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
            Skills: []shared.HrisSkill{
                shared.HrisSkill{
                    Level: unifiedgosdk.Pointer("Advanced"),
                    Name: unifiedgosdk.Pointer("Customer Service"),
                },
            },
            SsnSin: unifiedgosdk.Pointer("755-85-7843"),
            StorageQuotaAllocated: unifiedgosdk.Pointer[float64](1546194.0),
            StorageQuotaAvailable: unifiedgosdk.Pointer[float64](4136055.0),
            StorageQuotaUsed: unifiedgosdk.Pointer[float64](993805.0),
            Telephones: []shared.HrisTelephone{
                shared.HrisTelephone{
                    Telephone: "(980) 337-0594",
                    Type: shared.HrisTelephoneTypeWork.ToPointer(),
                },
                shared.HrisTelephone{
                    Telephone: "(840) 216-6463",
                    Type: shared.HrisTelephoneTypeWork.ToPointer(),
                },
            },
            TimeoffDaysTotal: unifiedgosdk.Pointer[float64](17.0),
            TimeoffDaysUsed: unifiedgosdk.Pointer[float64](11.0),
            Timezone: unifiedgosdk.Pointer("America/Nome"),
            Title: unifiedgosdk.Pointer("Corporate Functionality Executive"),
            UpdatedAt: types.MustNewTimeFromString("2023-12-05T05:55:02.281Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.HrisEmployee != nil {
        switch res.HrisEmployee.Mapped.Type {
            case shared.HrisEmployeeMappedTypeMapOfAny:
                // res.HrisEmployee.Mapped.MapOfAny is populated
            case shared.HrisEmployeeMappedTypeStr:
                // res.HrisEmployee.Mapped.Str is populated
            case shared.HrisEmployeeMappedTypeNumber:
                // res.HrisEmployee.Mapped.Number is populated
            case shared.HrisEmployeeMappedTypeBoolean:
                // res.HrisEmployee.Mapped.Boolean is populated
            case shared.HrisEmployeeMappedTypeArrayOfHrisEmployee5:
                // res.HrisEmployee.Mapped.ArrayOfHrisEmployee5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.PatchHrisEmployeeRequest](../../pkg/models/operations/patchhrisemployeerequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.PatchHrisEmployeeResponse](../../pkg/models/operations/patchhrisemployeeresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveHrisEmployee

Deletes the HrisEmployee identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeHrisEmployee" method="delete" path="/hris/{connection_id}/employee/{id}" -->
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

    res, err := s.Employee.RemoveHrisEmployee(ctx, operations.RemoveHrisEmployeeRequest{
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
| `request`                                                                                        | [operations.RemoveHrisEmployeeRequest](../../pkg/models/operations/removehrisemployeerequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.RemoveHrisEmployeeResponse](../../pkg/models/operations/removehrisemployeeresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateHrisEmployee

Updates the HrisEmployee identified by `id`. Provide the unified HrisEmployee fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateHrisEmployee" method="put" path="/hris/{connection_id}/employee/{id}" example="hris_employee" -->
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

    res, err := s.Employee.UpdateHrisEmployee(ctx, operations.UpdateHrisEmployeeRequest{
        HrisEmployee: shared.HrisEmployee{
            Address: &shared.PropertyHrisEmployeeAddress{
                Address1: unifiedgosdk.Pointer("1636 Anissa Circle"),
                Address2: unifiedgosdk.Pointer("Suite 844"),
                City: unifiedgosdk.Pointer("North Breanneberg"),
                CountryCode: unifiedgosdk.Pointer("US"),
                PostalCode: unifiedgosdk.Pointer("18978"),
                Region: unifiedgosdk.Pointer("South Dakota"),
                RegionCode: unifiedgosdk.Pointer("MN"),
            },
            Bio: unifiedgosdk.Pointer("sushi devotee, singer"),
            Compensation: []shared.HrisCompensation{
                shared.HrisCompensation{
                    Amount: unifiedgosdk.Pointer[float64](139000.0),
                    Currency: unifiedgosdk.Pointer("USD"),
                    Frequency: shared.HrisCompensationFrequencyYear.ToPointer(),
                    Notes: unifiedgosdk.Pointer("Soleo."),
                    StartAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
                    Type: shared.HrisCompensationTypeHourly.ToPointer(),
                },
            },
            CreatedAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            DateOfBirth: types.MustNewTimeFromString("1989-02-27"),
            Emails: []shared.HrisEmail{
                shared.HrisEmail{
                    Email: "milo.padberg@known-petal.com",
                    Type: shared.HrisEmailTypeWork.ToPointer(),
                },
            },
            EmployeeNumber: unifiedgosdk.Pointer("3qaL1eiPnL"),
            EmploymentStatus: shared.EmploymentStatusActive.ToPointer(),
            EmploymentType: shared.HrisEmployeeEmploymentTypeIntern.ToPointer(),
            Ethnicity: unifiedgosdk.Pointer("Two or More Races"),
            FirstName: unifiedgosdk.Pointer("Milo"),
            FlsaStatus: shared.FlsaStatusNonExempt.ToPointer(),
            Gender: shared.HrisEmployeeGenderTrans.ToPointer(),
            HasMfa: unifiedgosdk.Pointer(false),
            HiredAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
            ID: unifiedgosdk.Pointer("c0404038-43f7-496d-b70c-cf1cea93e118"),
            ImageURL: unifiedgosdk.Pointer("https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/male/512/52.jpg"),
            IsI9Verified: unifiedgosdk.Pointer(false),
            JobLevel: unifiedgosdk.Pointer("Intermediate"),
            LanguageLocale: unifiedgosdk.Pointer("en"),
            LastName: unifiedgosdk.Pointer("Padberg"),
            Locations: []shared.HrisLocation{},
            MaritalStatus: shared.HrisEmployeeMaritalStatusSingle.ToPointer(),
            Metadata: []shared.HrisMetadata{
                shared.HrisMetadata{
                    ExtraData: unifiedgosdk.Pointer(shared.CreateHrisMetadataExtraDataMapOfAny(
                        map[string]any{
                            "display_name": "Custom Property",
                        },
                    )),
                    Format: shared.HrisMetadataFormatText.ToPointer(),
                    ID: unifiedgosdk.Pointer("16465575-4d38-49a2-80c4-49c011fe8f0c"),
                    Namespace: unifiedgosdk.Pointer("custom"),
                    Slug: unifiedgosdk.Pointer("custom_property"),
                    Value: unifiedgosdk.Pointer(shared.CreateHrisMetadataValueStr(
                        "abundans",
                    )),
                },
            },
            Name: unifiedgosdk.Pointer("Milo Padberg"),
            PayFrequency: shared.PayFrequencyBiweekly.ToPointer(),
            Pronouns: unifiedgosdk.Pointer("he/him"),
            Relationships: []shared.HrisEmployeerelationship{},
            Salutation: unifiedgosdk.Pointer("Miss"),
            SeniorityStartedAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
            ServiceStartedAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
            Skills: []shared.HrisSkill{
                shared.HrisSkill{
                    Level: unifiedgosdk.Pointer("Advanced"),
                    Name: unifiedgosdk.Pointer("Customer Service"),
                },
            },
            SsnSin: unifiedgosdk.Pointer("755-85-7843"),
            StorageQuotaAllocated: unifiedgosdk.Pointer[float64](1546194.0),
            StorageQuotaAvailable: unifiedgosdk.Pointer[float64](4136055.0),
            StorageQuotaUsed: unifiedgosdk.Pointer[float64](993805.0),
            Telephones: []shared.HrisTelephone{
                shared.HrisTelephone{
                    Telephone: "(980) 337-0594",
                    Type: shared.HrisTelephoneTypeWork.ToPointer(),
                },
                shared.HrisTelephone{
                    Telephone: "(840) 216-6463",
                    Type: shared.HrisTelephoneTypeWork.ToPointer(),
                },
            },
            TimeoffDaysTotal: unifiedgosdk.Pointer[float64](17.0),
            TimeoffDaysUsed: unifiedgosdk.Pointer[float64](11.0),
            Timezone: unifiedgosdk.Pointer("America/Nome"),
            Title: unifiedgosdk.Pointer("Corporate Functionality Executive"),
            UpdatedAt: types.MustNewTimeFromString("2023-12-05T05:55:02.281Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.HrisEmployee != nil {
        switch res.HrisEmployee.Mapped.Type {
            case shared.HrisEmployeeMappedTypeMapOfAny:
                // res.HrisEmployee.Mapped.MapOfAny is populated
            case shared.HrisEmployeeMappedTypeStr:
                // res.HrisEmployee.Mapped.Str is populated
            case shared.HrisEmployeeMappedTypeNumber:
                // res.HrisEmployee.Mapped.Number is populated
            case shared.HrisEmployeeMappedTypeBoolean:
                // res.HrisEmployee.Mapped.Boolean is populated
            case shared.HrisEmployeeMappedTypeArrayOfHrisEmployee5:
                // res.HrisEmployee.Mapped.ArrayOfHrisEmployee5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.UpdateHrisEmployeeRequest](../../pkg/models/operations/updatehrisemployeerequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.UpdateHrisEmployeeResponse](../../pkg/models/operations/updatehrisemployeeresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |