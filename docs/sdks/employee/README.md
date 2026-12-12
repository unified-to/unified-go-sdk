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

Creates a HrisEmployee. Provide the unified HrisEmployee fields in the request body; they are mapped to the provider's API. Returns the created HrisEmployee.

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
                Address1: unifiedgosdk.Pointer("2702 Orlo Lake"),
                Address2: unifiedgosdk.Pointer("Apt. 163"),
                City: unifiedgosdk.Pointer("Emardton"),
                CountryCode: unifiedgosdk.Pointer("US"),
                PostalCode: unifiedgosdk.Pointer("84400-1711"),
                Region: unifiedgosdk.Pointer("California"),
                RegionCode: unifiedgosdk.Pointer("AZ"),
            },
            Bio: unifiedgosdk.Pointer("awareness supporter, grad"),
            Compensation: []shared.HrisCompensation{
                shared.HrisCompensation{
                    Amount: unifiedgosdk.Pointer[float64](152000.0),
                    Currency: unifiedgosdk.Pointer("USD"),
                    Frequency: shared.HrisCompensationFrequencyYear.ToPointer(),
                    Notes: unifiedgosdk.Pointer("Tergeo laborum laboriosam tutis."),
                    StartAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
                    Type: shared.HrisCompensationTypeHourly.ToPointer(),
                },
            },
            CreatedAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            DateOfBirth: types.MustNewTimeFromString("2001-04-22"),
            Emails: []shared.HrisEmail{
                shared.HrisEmail{
                    Email: "milo.padberg@known-petal.com",
                    Type: shared.HrisEmailTypeWork.ToPointer(),
                },
            },
            EmployeeNumber: unifiedgosdk.Pointer("Ot169CGuCk"),
            EmploymentStatus: shared.EmploymentStatusActive.ToPointer(),
            EmploymentType: shared.HrisEmployeeEmploymentTypePartTime.ToPointer(),
            FirstName: unifiedgosdk.Pointer("Milo"),
            FlsaStatus: shared.FlsaStatusExempt.ToPointer(),
            Gender: shared.HrisEmployeeGenderIntersex.ToPointer(),
            HasMfa: unifiedgosdk.Pointer(false),
            HiredAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
            ID: unifiedgosdk.Pointer("be6e6098-f9c0-4de6-821c-376b03342789"),
            ImageURL: unifiedgosdk.Pointer("https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/85.jpg"),
            IsI9Verified: unifiedgosdk.Pointer(false),
            JobLevel: unifiedgosdk.Pointer("Intermediate"),
            LanguageLocale: unifiedgosdk.Pointer("in"),
            LastName: unifiedgosdk.Pointer("Padberg"),
            Locations: []shared.HrisLocation{},
            MaritalStatus: shared.HrisEmployeeMaritalStatusMarried.ToPointer(),
            Metadata: []shared.HrisMetadata{
                shared.HrisMetadata{
                    ExtraData: unifiedgosdk.Pointer(shared.CreateHrisMetadataExtraDataMapOfAny(
                        map[string]any{
                            "display_name": "Custom Property",
                        },
                    )),
                    Format: shared.HrisMetadataFormatText.ToPointer(),
                    ID: unifiedgosdk.Pointer("0f95db4a-9778-4e1e-9651-443ebcf34386"),
                    Namespace: unifiedgosdk.Pointer("custom"),
                    Slug: unifiedgosdk.Pointer("custom_property"),
                    Value: unifiedgosdk.Pointer(shared.CreateHrisMetadataValueStr(
                        "celo",
                    )),
                },
            },
            Name: unifiedgosdk.Pointer("Milo Padberg"),
            PayFrequency: shared.PayFrequencyWeek.ToPointer(),
            Pronouns: unifiedgosdk.Pointer("she/her"),
            Relationships: []shared.HrisEmployeerelationship{
                shared.HrisEmployeerelationship{
                    Emails: []shared.HrisEmail{
                        shared.HrisEmail{
                            Email: "oscar.padberg@gmail.com",
                        },
                    },
                    Name: unifiedgosdk.Pointer("Oscar Padberg"),
                    Type: shared.HrisEmployeerelationshipTypeSibling.ToPointer(),
                },
                shared.HrisEmployeerelationship{
                    Emails: []shared.HrisEmail{
                        shared.HrisEmail{
                            Email: "norene.padberg@outlook.com",
                        },
                    },
                    Name: unifiedgosdk.Pointer("Norene Padberg"),
                    Type: shared.HrisEmployeerelationshipTypeOther.ToPointer(),
                },
            },
            Salutation: unifiedgosdk.Pointer("Mr."),
            SeniorityStartedAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
            ServiceStartedAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
            SsnSin: unifiedgosdk.Pointer("578-43-0805"),
            StorageQuotaAllocated: unifiedgosdk.Pointer[float64](1590710.0),
            StorageQuotaAvailable: unifiedgosdk.Pointer[float64](7688906.0),
            StorageQuotaUsed: unifiedgosdk.Pointer[float64](952356.0),
            Telephones: []shared.HrisTelephone{
                shared.HrisTelephone{
                    Telephone: "(980) 337-0594",
                    Type: shared.HrisTelephoneTypeFax.ToPointer(),
                },
            },
            TimeoffDaysTotal: unifiedgosdk.Pointer[float64](17.0),
            TimeoffDaysUsed: unifiedgosdk.Pointer[float64](9.0),
            Timezone: unifiedgosdk.Pointer("Europe/Ljubljana"),
            Title: unifiedgosdk.Pointer("Corporate Functionality Executive"),
            UpdatedAt: types.MustNewTimeFromString("2023-03-24T01:12:04.353Z"),
            Visas: []shared.HrisVisa{
                shared.HrisVisa{
                    CountryCode: unifiedgosdk.Pointer("GB"),
                    ExpiresAt: types.MustNewTimeFromString("2024-12-12"),
                    IssuedAt: types.MustNewTimeFromString("2019-09-16"),
                    Number: unifiedgosdk.Pointer("5IAUGV7U7"),
                    OriginalType: unifiedgosdk.Pointer("L-1"),
                    Status: shared.HrisVisaStatusActive.ToPointer(),
                    Type: shared.HrisVisaTypeVisa.ToPointer(),
                },
            },
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.HrisEmployee != nil {
        // handle response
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
        // handle response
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

Returns a list of HrisEmployees. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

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

Updates the HrisEmployee identified by `id`. Provide the unified HrisEmployee fields to change in the request body.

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
                Address1: unifiedgosdk.Pointer("2702 Orlo Lake"),
                Address2: unifiedgosdk.Pointer("Apt. 163"),
                City: unifiedgosdk.Pointer("Emardton"),
                CountryCode: unifiedgosdk.Pointer("US"),
                PostalCode: unifiedgosdk.Pointer("84400-1711"),
                Region: unifiedgosdk.Pointer("California"),
                RegionCode: unifiedgosdk.Pointer("AZ"),
            },
            Bio: unifiedgosdk.Pointer("awareness supporter, grad"),
            Compensation: []shared.HrisCompensation{
                shared.HrisCompensation{
                    Amount: unifiedgosdk.Pointer[float64](152000.0),
                    Currency: unifiedgosdk.Pointer("USD"),
                    Frequency: shared.HrisCompensationFrequencyYear.ToPointer(),
                    Notes: unifiedgosdk.Pointer("Tergeo laborum laboriosam tutis."),
                    StartAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
                    Type: shared.HrisCompensationTypeHourly.ToPointer(),
                },
            },
            CreatedAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            DateOfBirth: types.MustNewTimeFromString("2001-04-22"),
            Emails: []shared.HrisEmail{
                shared.HrisEmail{
                    Email: "milo.padberg@known-petal.com",
                    Type: shared.HrisEmailTypeWork.ToPointer(),
                },
            },
            EmployeeNumber: unifiedgosdk.Pointer("Ot169CGuCk"),
            EmploymentStatus: shared.EmploymentStatusActive.ToPointer(),
            EmploymentType: shared.HrisEmployeeEmploymentTypePartTime.ToPointer(),
            FirstName: unifiedgosdk.Pointer("Milo"),
            FlsaStatus: shared.FlsaStatusExempt.ToPointer(),
            Gender: shared.HrisEmployeeGenderIntersex.ToPointer(),
            HasMfa: unifiedgosdk.Pointer(false),
            HiredAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
            ID: unifiedgosdk.Pointer("cfe50442-0af7-4f93-a580-3ccb91301fdd"),
            ImageURL: unifiedgosdk.Pointer("https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/85.jpg"),
            IsI9Verified: unifiedgosdk.Pointer(false),
            JobLevel: unifiedgosdk.Pointer("Intermediate"),
            LanguageLocale: unifiedgosdk.Pointer("in"),
            LastName: unifiedgosdk.Pointer("Padberg"),
            Locations: []shared.HrisLocation{},
            MaritalStatus: shared.HrisEmployeeMaritalStatusMarried.ToPointer(),
            Metadata: []shared.HrisMetadata{
                shared.HrisMetadata{
                    ExtraData: unifiedgosdk.Pointer(shared.CreateHrisMetadataExtraDataMapOfAny(
                        map[string]any{
                            "display_name": "Custom Property",
                        },
                    )),
                    Format: shared.HrisMetadataFormatText.ToPointer(),
                    ID: unifiedgosdk.Pointer("663b9ae0-c1f9-4b5b-8fb2-c77b2724b577"),
                    Namespace: unifiedgosdk.Pointer("custom"),
                    Slug: unifiedgosdk.Pointer("custom_property"),
                    Value: unifiedgosdk.Pointer(shared.CreateHrisMetadataValueStr(
                        "celo",
                    )),
                },
            },
            Name: unifiedgosdk.Pointer("Milo Padberg"),
            PayFrequency: shared.PayFrequencyWeek.ToPointer(),
            Pronouns: unifiedgosdk.Pointer("she/her"),
            Relationships: []shared.HrisEmployeerelationship{
                shared.HrisEmployeerelationship{
                    Emails: []shared.HrisEmail{
                        shared.HrisEmail{
                            Email: "oscar.padberg@gmail.com",
                        },
                    },
                    Name: unifiedgosdk.Pointer("Oscar Padberg"),
                    Type: shared.HrisEmployeerelationshipTypeSibling.ToPointer(),
                },
                shared.HrisEmployeerelationship{
                    Emails: []shared.HrisEmail{
                        shared.HrisEmail{
                            Email: "norene.padberg@outlook.com",
                        },
                    },
                    Name: unifiedgosdk.Pointer("Norene Padberg"),
                    Type: shared.HrisEmployeerelationshipTypeOther.ToPointer(),
                },
            },
            Salutation: unifiedgosdk.Pointer("Mr."),
            SeniorityStartedAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
            ServiceStartedAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
            SsnSin: unifiedgosdk.Pointer("578-43-0805"),
            StorageQuotaAllocated: unifiedgosdk.Pointer[float64](1590710.0),
            StorageQuotaAvailable: unifiedgosdk.Pointer[float64](7688906.0),
            StorageQuotaUsed: unifiedgosdk.Pointer[float64](952356.0),
            Telephones: []shared.HrisTelephone{
                shared.HrisTelephone{
                    Telephone: "(980) 337-0594",
                    Type: shared.HrisTelephoneTypeFax.ToPointer(),
                },
            },
            TimeoffDaysTotal: unifiedgosdk.Pointer[float64](17.0),
            TimeoffDaysUsed: unifiedgosdk.Pointer[float64](9.0),
            Timezone: unifiedgosdk.Pointer("Europe/Ljubljana"),
            Title: unifiedgosdk.Pointer("Corporate Functionality Executive"),
            UpdatedAt: types.MustNewTimeFromString("2023-03-24T01:12:04.367Z"),
            Visas: []shared.HrisVisa{
                shared.HrisVisa{
                    CountryCode: unifiedgosdk.Pointer("GB"),
                    ExpiresAt: types.MustNewTimeFromString("2024-12-12"),
                    IssuedAt: types.MustNewTimeFromString("2019-09-16"),
                    Number: unifiedgosdk.Pointer("5IAUGV7U7"),
                    OriginalType: unifiedgosdk.Pointer("L-1"),
                    Status: shared.HrisVisaStatusActive.ToPointer(),
                    Type: shared.HrisVisaTypeVisa.ToPointer(),
                },
            },
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.HrisEmployee != nil {
        // handle response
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

Updates the HrisEmployee identified by `id`. Provide the unified HrisEmployee fields to change in the request body.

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
                Address1: unifiedgosdk.Pointer("2702 Orlo Lake"),
                Address2: unifiedgosdk.Pointer("Apt. 163"),
                City: unifiedgosdk.Pointer("Emardton"),
                CountryCode: unifiedgosdk.Pointer("US"),
                PostalCode: unifiedgosdk.Pointer("84400-1711"),
                Region: unifiedgosdk.Pointer("California"),
                RegionCode: unifiedgosdk.Pointer("AZ"),
            },
            Bio: unifiedgosdk.Pointer("awareness supporter, grad"),
            Compensation: []shared.HrisCompensation{
                shared.HrisCompensation{
                    Amount: unifiedgosdk.Pointer[float64](152000.0),
                    Currency: unifiedgosdk.Pointer("USD"),
                    Frequency: shared.HrisCompensationFrequencyYear.ToPointer(),
                    Notes: unifiedgosdk.Pointer("Tergeo laborum laboriosam tutis."),
                    StartAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
                    Type: shared.HrisCompensationTypeHourly.ToPointer(),
                },
            },
            CreatedAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            DateOfBirth: types.MustNewTimeFromString("2001-04-22"),
            Emails: []shared.HrisEmail{
                shared.HrisEmail{
                    Email: "milo.padberg@known-petal.com",
                    Type: shared.HrisEmailTypeWork.ToPointer(),
                },
            },
            EmployeeNumber: unifiedgosdk.Pointer("Ot169CGuCk"),
            EmploymentStatus: shared.EmploymentStatusActive.ToPointer(),
            EmploymentType: shared.HrisEmployeeEmploymentTypePartTime.ToPointer(),
            FirstName: unifiedgosdk.Pointer("Milo"),
            FlsaStatus: shared.FlsaStatusExempt.ToPointer(),
            Gender: shared.HrisEmployeeGenderIntersex.ToPointer(),
            HasMfa: unifiedgosdk.Pointer(false),
            HiredAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
            ID: unifiedgosdk.Pointer("cfe50442-0af7-4f93-a580-3ccb91301fdd"),
            ImageURL: unifiedgosdk.Pointer("https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/85.jpg"),
            IsI9Verified: unifiedgosdk.Pointer(false),
            JobLevel: unifiedgosdk.Pointer("Intermediate"),
            LanguageLocale: unifiedgosdk.Pointer("in"),
            LastName: unifiedgosdk.Pointer("Padberg"),
            Locations: []shared.HrisLocation{},
            MaritalStatus: shared.HrisEmployeeMaritalStatusMarried.ToPointer(),
            Metadata: []shared.HrisMetadata{
                shared.HrisMetadata{
                    ExtraData: unifiedgosdk.Pointer(shared.CreateHrisMetadataExtraDataMapOfAny(
                        map[string]any{
                            "display_name": "Custom Property",
                        },
                    )),
                    Format: shared.HrisMetadataFormatText.ToPointer(),
                    ID: unifiedgosdk.Pointer("663b9ae0-c1f9-4b5b-8fb2-c77b2724b577"),
                    Namespace: unifiedgosdk.Pointer("custom"),
                    Slug: unifiedgosdk.Pointer("custom_property"),
                    Value: unifiedgosdk.Pointer(shared.CreateHrisMetadataValueStr(
                        "celo",
                    )),
                },
            },
            Name: unifiedgosdk.Pointer("Milo Padberg"),
            PayFrequency: shared.PayFrequencyWeek.ToPointer(),
            Pronouns: unifiedgosdk.Pointer("she/her"),
            Relationships: []shared.HrisEmployeerelationship{
                shared.HrisEmployeerelationship{
                    Emails: []shared.HrisEmail{
                        shared.HrisEmail{
                            Email: "oscar.padberg@gmail.com",
                        },
                    },
                    Name: unifiedgosdk.Pointer("Oscar Padberg"),
                    Type: shared.HrisEmployeerelationshipTypeSibling.ToPointer(),
                },
                shared.HrisEmployeerelationship{
                    Emails: []shared.HrisEmail{
                        shared.HrisEmail{
                            Email: "norene.padberg@outlook.com",
                        },
                    },
                    Name: unifiedgosdk.Pointer("Norene Padberg"),
                    Type: shared.HrisEmployeerelationshipTypeOther.ToPointer(),
                },
            },
            Salutation: unifiedgosdk.Pointer("Mr."),
            SeniorityStartedAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
            ServiceStartedAt: types.MustNewTimeFromString("2019-09-16T15:08:53.262Z"),
            SsnSin: unifiedgosdk.Pointer("578-43-0805"),
            StorageQuotaAllocated: unifiedgosdk.Pointer[float64](1590710.0),
            StorageQuotaAvailable: unifiedgosdk.Pointer[float64](7688906.0),
            StorageQuotaUsed: unifiedgosdk.Pointer[float64](952356.0),
            Telephones: []shared.HrisTelephone{
                shared.HrisTelephone{
                    Telephone: "(980) 337-0594",
                    Type: shared.HrisTelephoneTypeFax.ToPointer(),
                },
            },
            TimeoffDaysTotal: unifiedgosdk.Pointer[float64](17.0),
            TimeoffDaysUsed: unifiedgosdk.Pointer[float64](9.0),
            Timezone: unifiedgosdk.Pointer("Europe/Ljubljana"),
            Title: unifiedgosdk.Pointer("Corporate Functionality Executive"),
            UpdatedAt: types.MustNewTimeFromString("2023-03-24T01:12:04.367Z"),
            Visas: []shared.HrisVisa{
                shared.HrisVisa{
                    CountryCode: unifiedgosdk.Pointer("GB"),
                    ExpiresAt: types.MustNewTimeFromString("2024-12-12"),
                    IssuedAt: types.MustNewTimeFromString("2019-09-16"),
                    Number: unifiedgosdk.Pointer("5IAUGV7U7"),
                    OriginalType: unifiedgosdk.Pointer("L-1"),
                    Status: shared.HrisVisaStatusActive.ToPointer(),
                    Type: shared.HrisVisaTypeVisa.ToPointer(),
                },
            },
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.HrisEmployee != nil {
        // handle response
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