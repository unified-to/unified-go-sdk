# Repairorder

## Overview

### Available Operations

* [CreateDmsRepairorder](#createdmsrepairorder) - Create a repairorder
* [GetDmsRepairorder](#getdmsrepairorder) - Retrieve a repairorder
* [ListDmsRepairorders](#listdmsrepairorders) - List all repairorders
* [PatchDmsRepairorder](#patchdmsrepairorder) - Update a repairorder
* [UpdateDmsRepairorder](#updatedmsrepairorder) - Update a repairorder

## CreateDmsRepairorder

Creates a DmsRepairorder. Provide the unified DmsRepairorder fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created DmsRepairorder.

### Example Usage

<!-- UsageSnippet language="go" operationID="createDmsRepairorder" method="post" path="/dms/{connection_id}/repairorder" example="dms_repairorder" -->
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

    res, err := s.Repairorder.CreateDmsRepairorder(ctx, operations.CreateDmsRepairorderRequest{
        DmsRepairorder: shared.DmsRepairorder{
            BalanceAmount: unifiedgosdk.Pointer[float64](3193.86),
            CompletedAt: types.MustNewTimeFromString("2026-12-12T11:21:28.134Z"),
            CreatedAt: types.MustNewTimeFromString("2022-10-25T15:50:48.007Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            DiscountAmount: unifiedgosdk.Pointer[float64](0.0),
            EstimateAmount: unifiedgosdk.Pointer[float64](3264.0),
            ID: unifiedgosdk.Pointer("31af550a-f111-4f27-91e0-fd251abc12d9"),
            Jobs: []shared.DmsRepairorderJob{
                shared.DmsRepairorderJob{
                    ActualHours: unifiedgosdk.Pointer[float64](3.6),
                    Cause: unifiedgosdk.Pointer("Scheduled maintenance"),
                    Complaint: unifiedgosdk.Pointer("Due for service"),
                    Correction: unifiedgosdk.Pointer("Aufero cumque vicinus aptus assumenda quis aptus."),
                    ID: unifiedgosdk.Pointer("80f1cab7-d5de-4760-a974-41acc7e5577e"),
                    LaborAmount: unifiedgosdk.Pointer[float64](681.6),
                    Labors: []shared.DmsRepairorderLabor{
                        shared.DmsRepairorderLabor{
                            ID: unifiedgosdk.Pointer("9e253dfc-7a53-4f51-b296-8a00cf6a5a3d"),
                            PayType: shared.DmsRepairorderLaborPayTypeWarranty.ToPointer(),
                            RateAmount: unifiedgosdk.Pointer[float64](213.0),
                            SoldHours: unifiedgosdk.Pointer[float64](3.2),
                            TechnicianUserIds: []string{},
                            TotalAmount: unifiedgosdk.Pointer[float64](681.6),
                        },
                    },
                    Name: unifiedgosdk.Pointer("Customer concern"),
                    Number: unifiedgosdk.Pointer("A"),
                    Parts: []shared.DmsPartline{},
                    PartsAmount: unifiedgosdk.Pointer[float64](0.0),
                    PayType: shared.DmsRepairorderJobPayTypeWarranty.ToPointer(),
                    SoldHours: unifiedgosdk.Pointer[float64](3.2),
                    Status: shared.DmsRepairorderJobStatusCompleted.ToPointer(),
                    TechnicianUserIds: []string{},
                    TotalAmount: unifiedgosdk.Pointer[float64](681.6),
                },
                shared.DmsRepairorderJob{
                    ActualHours: unifiedgosdk.Pointer[float64](3.0),
                    Cause: unifiedgosdk.Pointer("Worn brake pads"),
                    Complaint: unifiedgosdk.Pointer("Vibration at highway speed"),
                    Correction: unifiedgosdk.Pointer("Somnus avaritia utroque vulnero ullam ancilla."),
                    ID: unifiedgosdk.Pointer("e01542ed-d5eb-4e5b-a666-90d3f90a27f7"),
                    LaborAmount: unifiedgosdk.Pointer[float64](446.4),
                    Labors: []shared.DmsRepairorderLabor{
                        shared.DmsRepairorderLabor{
                            ID: unifiedgosdk.Pointer("e4df8c89-a763-4b1c-8545-8c15638436dc"),
                            PayType: shared.DmsRepairorderLaborPayTypeWarranty.ToPointer(),
                            RateAmount: unifiedgosdk.Pointer[float64](144.0),
                            SoldHours: unifiedgosdk.Pointer[float64](3.1),
                            TechnicianUserIds: []string{},
                            TotalAmount: unifiedgosdk.Pointer[float64](446.4),
                        },
                    },
                    Name: unifiedgosdk.Pointer("Customer concern"),
                    Number: unifiedgosdk.Pointer("B"),
                    Parts: []shared.DmsPartline{
                        shared.DmsPartline{
                            ID: unifiedgosdk.Pointer("57a2d1c4-ebcb-498a-a0e0-0c672d0522cb"),
                            PayType: shared.DmsPartlinePayTypeWarranty.ToPointer(),
                            Quantity: unifiedgosdk.Pointer[float64](4.0),
                            QuantityOrdered: unifiedgosdk.Pointer[float64](4.0),
                            TotalAmount: unifiedgosdk.Pointer[float64](890.44),
                            UnitPriceAmount: unifiedgosdk.Pointer[float64](222.61),
                        },
                        shared.DmsPartline{
                            ID: unifiedgosdk.Pointer("ebbc5dcb-0c9a-4845-a2e3-0fb38eafdedf"),
                            PayType: shared.DmsPartlinePayTypeWarranty.ToPointer(),
                            Quantity: unifiedgosdk.Pointer[float64](2.0),
                            QuantityOrdered: unifiedgosdk.Pointer[float64](2.0),
                            TotalAmount: unifiedgosdk.Pointer[float64](216.18),
                            UnitPriceAmount: unifiedgosdk.Pointer[float64](108.09),
                        },
                    },
                    PartsAmount: unifiedgosdk.Pointer[float64](1106.6200000000001),
                    PayType: shared.DmsRepairorderJobPayTypeWarranty.ToPointer(),
                    SoldHours: unifiedgosdk.Pointer[float64](3.1),
                    Status: shared.DmsRepairorderJobStatusCompleted.ToPointer(),
                    TechnicianUserIds: []string{},
                    TotalAmount: unifiedgosdk.Pointer[float64](1553.02),
                },
                shared.DmsRepairorderJob{
                    ActualHours: unifiedgosdk.Pointer[float64](1.5),
                    Cause: unifiedgosdk.Pointer("Scheduled maintenance"),
                    Complaint: unifiedgosdk.Pointer("Noise when braking"),
                    Correction: unifiedgosdk.Pointer("Degero theca natus."),
                    ID: unifiedgosdk.Pointer("0267fbd0-f749-417b-ac84-c2ba771fddbf"),
                    LaborAmount: unifiedgosdk.Pointer[float64](232.4),
                    Labors: []shared.DmsRepairorderLabor{
                        shared.DmsRepairorderLabor{
                            ID: unifiedgosdk.Pointer("b871e757-6c06-438b-a399-48fc8a50e6ee"),
                            PayType: shared.DmsRepairorderLaborPayTypeCustomer.ToPointer(),
                            RateAmount: unifiedgosdk.Pointer[float64](166.0),
                            SoldHours: unifiedgosdk.Pointer[float64](1.4),
                            TechnicianUserIds: []string{},
                            TotalAmount: unifiedgosdk.Pointer[float64](232.4),
                        },
                    },
                    Name: unifiedgosdk.Pointer("Customer concern"),
                    Number: unifiedgosdk.Pointer("C"),
                    Parts: []shared.DmsPartline{
                        shared.DmsPartline{
                            ID: unifiedgosdk.Pointer("03c822d1-688a-46d6-bf7b-4692c3dfd346"),
                            PayType: shared.DmsPartlinePayTypeCustomer.ToPointer(),
                            Quantity: unifiedgosdk.Pointer[float64](1.0),
                            QuantityOrdered: unifiedgosdk.Pointer[float64](1.0),
                            TotalAmount: unifiedgosdk.Pointer[float64](216.02),
                            UnitPriceAmount: unifiedgosdk.Pointer[float64](216.02),
                        },
                        shared.DmsPartline{
                            ID: unifiedgosdk.Pointer("f5c08d04-4c7b-4268-8aed-0e05e8a5b822"),
                            PayType: shared.DmsPartlinePayTypeCustomer.ToPointer(),
                            Quantity: unifiedgosdk.Pointer[float64](2.0),
                            QuantityOrdered: unifiedgosdk.Pointer[float64](2.0),
                            TotalAmount: unifiedgosdk.Pointer[float64](358.16),
                            UnitPriceAmount: unifiedgosdk.Pointer[float64](179.08),
                        },
                    },
                    PartsAmount: unifiedgosdk.Pointer[float64](574.1800000000001),
                    PayType: shared.DmsRepairorderJobPayTypeCustomer.ToPointer(),
                    SoldHours: unifiedgosdk.Pointer[float64](1.4),
                    Status: shared.DmsRepairorderJobStatusCompleted.ToPointer(),
                    TechnicianUserIds: []string{},
                    TotalAmount: unifiedgosdk.Pointer[float64](806.58),
                },
            },
            LaborAmount: unifiedgosdk.Pointer[float64](1360.4),
            Metadata: []shared.DmsMetadata{},
            MiscAmount: unifiedgosdk.Pointer[float64](35.0),
            Number: unifiedgosdk.Pointer("143398"),
            OdometerIn: unifiedgosdk.Pointer[float64](7776.0),
            OdometerOut: unifiedgosdk.Pointer[float64](7776.0),
            OdometerUnit: shared.DmsRepairorderOdometerUnitMiles.ToPointer(),
            OpenedAt: types.MustNewTimeFromString("2025-02-24T13:44:27.493Z"),
            PartsAmount: unifiedgosdk.Pointer[float64](1680.8000000000002),
            PayType: shared.DmsRepairorderPayTypeWarranty.ToPointer(),
            PromisedAt: types.MustNewTimeFromString("2025-02-25T21:44:27.493Z"),
            PurchaseOrderNumber: unifiedgosdk.Pointer("182743"),
            Status: shared.DmsRepairorderStatusCompleted.ToPointer(),
            SubletAmount: unifiedgosdk.Pointer[float64](0.0),
            TagNumber: unifiedgosdk.Pointer("758"),
            TaxAmount: unifiedgosdk.Pointer[float64](117.66),
            TechnicianUserIds: []string{},
            TotalAmount: unifiedgosdk.Pointer[float64](3193.86),
            Totals: []shared.DmsRepairorderTotal{
                shared.DmsRepairorderTotal{
                    DiscountAmount: unifiedgosdk.Pointer[float64](0.0),
                    LaborAmount: unifiedgosdk.Pointer[float64](232.4),
                    PartsAmount: unifiedgosdk.Pointer[float64](574.1800000000001),
                    PayType: shared.DmsRepairorderTotalPayTypeCustomer.ToPointer(),
                    SubletAmount: unifiedgosdk.Pointer[float64](0.0),
                    TotalAmount: unifiedgosdk.Pointer[float64](806.58),
                },
                shared.DmsRepairorderTotal{
                    DiscountAmount: unifiedgosdk.Pointer[float64](0.0),
                    LaborAmount: unifiedgosdk.Pointer[float64](1128.0),
                    PartsAmount: unifiedgosdk.Pointer[float64](1106.6200000000001),
                    PayType: shared.DmsRepairorderTotalPayTypeWarranty.ToPointer(),
                    SubletAmount: unifiedgosdk.Pointer[float64](0.0),
                    TotalAmount: unifiedgosdk.Pointer[float64](2234.62),
                },
            },
            TransportType: shared.DmsRepairorderTransportTypeLoaner.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2025-12-20T13:43:23.277Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.DmsRepairorder != nil {
        switch res.DmsRepairorder.Mapped.Type {
            case shared.DmsRepairorderMappedTypeMapOfAny:
                // res.DmsRepairorder.Mapped.MapOfAny is populated
            case shared.DmsRepairorderMappedTypeStr:
                // res.DmsRepairorder.Mapped.Str is populated
            case shared.DmsRepairorderMappedTypeNumber:
                // res.DmsRepairorder.Mapped.Number is populated
            case shared.DmsRepairorderMappedTypeBoolean:
                // res.DmsRepairorder.Mapped.Boolean is populated
            case shared.DmsRepairorderMappedTypeArrayOfDmsRepairorder5:
                // res.DmsRepairorder.Mapped.ArrayOfDmsRepairorder5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.CreateDmsRepairorderRequest](../../pkg/models/operations/createdmsrepairorderrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.CreateDmsRepairorderResponse](../../pkg/models/operations/createdmsrepairorderresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetDmsRepairorder

Retrieves a single DmsRepairorder by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getDmsRepairorder" method="get" path="/dms/{connection_id}/repairorder/{id}" -->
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

    res, err := s.Repairorder.GetDmsRepairorder(ctx, operations.GetDmsRepairorderRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.DmsRepairorder != nil {
        switch res.DmsRepairorder.Mapped.Type {
            case shared.DmsRepairorderMappedTypeMapOfAny:
                // res.DmsRepairorder.Mapped.MapOfAny is populated
            case shared.DmsRepairorderMappedTypeStr:
                // res.DmsRepairorder.Mapped.Str is populated
            case shared.DmsRepairorderMappedTypeNumber:
                // res.DmsRepairorder.Mapped.Number is populated
            case shared.DmsRepairorderMappedTypeBoolean:
                // res.DmsRepairorder.Mapped.Boolean is populated
            case shared.DmsRepairorderMappedTypeArrayOfDmsRepairorder5:
                // res.DmsRepairorder.Mapped.ArrayOfDmsRepairorder5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.GetDmsRepairorderRequest](../../pkg/models/operations/getdmsrepairorderrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.GetDmsRepairorderResponse](../../pkg/models/operations/getdmsrepairorderresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListDmsRepairorders

Returns a list of DmsRepairorders. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listDmsRepairorders" method="get" path="/dms/{connection_id}/repairorder" -->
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

    res, err := s.Repairorder.ListDmsRepairorders(ctx, operations.ListDmsRepairordersRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.DmsRepairorders != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.ListDmsRepairordersRequest](../../pkg/models/operations/listdmsrepairordersrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.ListDmsRepairordersResponse](../../pkg/models/operations/listdmsrepairordersresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchDmsRepairorder

Updates the DmsRepairorder identified by `id`. Provide the unified DmsRepairorder fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchDmsRepairorder" method="patch" path="/dms/{connection_id}/repairorder/{id}" example="dms_repairorder" -->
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

    res, err := s.Repairorder.PatchDmsRepairorder(ctx, operations.PatchDmsRepairorderRequest{
        DmsRepairorder: shared.DmsRepairorder{
            BalanceAmount: unifiedgosdk.Pointer[float64](3193.86),
            CompletedAt: types.MustNewTimeFromString("2026-12-12T11:21:28.155Z"),
            CreatedAt: types.MustNewTimeFromString("2022-10-25T15:50:48.007Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            DiscountAmount: unifiedgosdk.Pointer[float64](0.0),
            EstimateAmount: unifiedgosdk.Pointer[float64](3264.0),
            ID: unifiedgosdk.Pointer("00eb15c7-bc73-4434-8269-e104793be720"),
            Jobs: []shared.DmsRepairorderJob{
                shared.DmsRepairorderJob{
                    ActualHours: unifiedgosdk.Pointer[float64](3.6),
                    Cause: unifiedgosdk.Pointer("Scheduled maintenance"),
                    Complaint: unifiedgosdk.Pointer("Due for service"),
                    Correction: unifiedgosdk.Pointer("Aufero cumque vicinus aptus assumenda quis aptus."),
                    ID: unifiedgosdk.Pointer("ee568359-dea8-49d7-9397-c13a58bef2ae"),
                    LaborAmount: unifiedgosdk.Pointer[float64](681.6),
                    Labors: []shared.DmsRepairorderLabor{
                        shared.DmsRepairorderLabor{
                            ID: unifiedgosdk.Pointer("2b459536-6fc1-45b3-869b-9f4fa2d66e1f"),
                            PayType: shared.DmsRepairorderLaborPayTypeWarranty.ToPointer(),
                            RateAmount: unifiedgosdk.Pointer[float64](213.0),
                            SoldHours: unifiedgosdk.Pointer[float64](3.2),
                            TechnicianUserIds: []string{},
                            TotalAmount: unifiedgosdk.Pointer[float64](681.6),
                        },
                    },
                    Name: unifiedgosdk.Pointer("Customer concern"),
                    Number: unifiedgosdk.Pointer("A"),
                    Parts: []shared.DmsPartline{},
                    PartsAmount: unifiedgosdk.Pointer[float64](0.0),
                    PayType: shared.DmsRepairorderJobPayTypeWarranty.ToPointer(),
                    SoldHours: unifiedgosdk.Pointer[float64](3.2),
                    Status: shared.DmsRepairorderJobStatusCompleted.ToPointer(),
                    TechnicianUserIds: []string{},
                    TotalAmount: unifiedgosdk.Pointer[float64](681.6),
                },
                shared.DmsRepairorderJob{
                    ActualHours: unifiedgosdk.Pointer[float64](3.0),
                    Cause: unifiedgosdk.Pointer("Worn brake pads"),
                    Complaint: unifiedgosdk.Pointer("Vibration at highway speed"),
                    Correction: unifiedgosdk.Pointer("Somnus avaritia utroque vulnero ullam ancilla."),
                    ID: unifiedgosdk.Pointer("08dfa9af-c60c-4696-8ac1-3c0544663b0d"),
                    LaborAmount: unifiedgosdk.Pointer[float64](446.4),
                    Labors: []shared.DmsRepairorderLabor{
                        shared.DmsRepairorderLabor{
                            ID: unifiedgosdk.Pointer("ec40e7c7-1997-473d-b639-4cc0724febf3"),
                            PayType: shared.DmsRepairorderLaborPayTypeWarranty.ToPointer(),
                            RateAmount: unifiedgosdk.Pointer[float64](144.0),
                            SoldHours: unifiedgosdk.Pointer[float64](3.1),
                            TechnicianUserIds: []string{},
                            TotalAmount: unifiedgosdk.Pointer[float64](446.4),
                        },
                    },
                    Name: unifiedgosdk.Pointer("Customer concern"),
                    Number: unifiedgosdk.Pointer("B"),
                    Parts: []shared.DmsPartline{
                        shared.DmsPartline{
                            ID: unifiedgosdk.Pointer("f613b553-a7d7-431a-8b8f-6c8c2cf17ed2"),
                            PayType: shared.DmsPartlinePayTypeWarranty.ToPointer(),
                            Quantity: unifiedgosdk.Pointer[float64](4.0),
                            QuantityOrdered: unifiedgosdk.Pointer[float64](4.0),
                            TotalAmount: unifiedgosdk.Pointer[float64](890.44),
                            UnitPriceAmount: unifiedgosdk.Pointer[float64](222.61),
                        },
                        shared.DmsPartline{
                            ID: unifiedgosdk.Pointer("60cfea36-a97a-4703-be4d-da8ceb51ad2c"),
                            PayType: shared.DmsPartlinePayTypeWarranty.ToPointer(),
                            Quantity: unifiedgosdk.Pointer[float64](2.0),
                            QuantityOrdered: unifiedgosdk.Pointer[float64](2.0),
                            TotalAmount: unifiedgosdk.Pointer[float64](216.18),
                            UnitPriceAmount: unifiedgosdk.Pointer[float64](108.09),
                        },
                    },
                    PartsAmount: unifiedgosdk.Pointer[float64](1106.6200000000001),
                    PayType: shared.DmsRepairorderJobPayTypeWarranty.ToPointer(),
                    SoldHours: unifiedgosdk.Pointer[float64](3.1),
                    Status: shared.DmsRepairorderJobStatusCompleted.ToPointer(),
                    TechnicianUserIds: []string{},
                    TotalAmount: unifiedgosdk.Pointer[float64](1553.02),
                },
                shared.DmsRepairorderJob{
                    ActualHours: unifiedgosdk.Pointer[float64](1.5),
                    Cause: unifiedgosdk.Pointer("Scheduled maintenance"),
                    Complaint: unifiedgosdk.Pointer("Noise when braking"),
                    Correction: unifiedgosdk.Pointer("Degero theca natus."),
                    ID: unifiedgosdk.Pointer("f5cc4e74-4d66-496e-aa92-9f201cd6a875"),
                    LaborAmount: unifiedgosdk.Pointer[float64](232.4),
                    Labors: []shared.DmsRepairorderLabor{
                        shared.DmsRepairorderLabor{
                            ID: unifiedgosdk.Pointer("aae898de-ba10-43e6-bec7-9cd8fc5ea3c3"),
                            PayType: shared.DmsRepairorderLaborPayTypeCustomer.ToPointer(),
                            RateAmount: unifiedgosdk.Pointer[float64](166.0),
                            SoldHours: unifiedgosdk.Pointer[float64](1.4),
                            TechnicianUserIds: []string{},
                            TotalAmount: unifiedgosdk.Pointer[float64](232.4),
                        },
                    },
                    Name: unifiedgosdk.Pointer("Customer concern"),
                    Number: unifiedgosdk.Pointer("C"),
                    Parts: []shared.DmsPartline{
                        shared.DmsPartline{
                            ID: unifiedgosdk.Pointer("caa5c893-c384-4abd-975d-dbf94581dbbd"),
                            PayType: shared.DmsPartlinePayTypeCustomer.ToPointer(),
                            Quantity: unifiedgosdk.Pointer[float64](1.0),
                            QuantityOrdered: unifiedgosdk.Pointer[float64](1.0),
                            TotalAmount: unifiedgosdk.Pointer[float64](216.02),
                            UnitPriceAmount: unifiedgosdk.Pointer[float64](216.02),
                        },
                        shared.DmsPartline{
                            ID: unifiedgosdk.Pointer("7ee30165-c6fd-4846-95ff-489379395fc0"),
                            PayType: shared.DmsPartlinePayTypeCustomer.ToPointer(),
                            Quantity: unifiedgosdk.Pointer[float64](2.0),
                            QuantityOrdered: unifiedgosdk.Pointer[float64](2.0),
                            TotalAmount: unifiedgosdk.Pointer[float64](358.16),
                            UnitPriceAmount: unifiedgosdk.Pointer[float64](179.08),
                        },
                    },
                    PartsAmount: unifiedgosdk.Pointer[float64](574.1800000000001),
                    PayType: shared.DmsRepairorderJobPayTypeCustomer.ToPointer(),
                    SoldHours: unifiedgosdk.Pointer[float64](1.4),
                    Status: shared.DmsRepairorderJobStatusCompleted.ToPointer(),
                    TechnicianUserIds: []string{},
                    TotalAmount: unifiedgosdk.Pointer[float64](806.58),
                },
            },
            LaborAmount: unifiedgosdk.Pointer[float64](1360.4),
            Metadata: []shared.DmsMetadata{},
            MiscAmount: unifiedgosdk.Pointer[float64](35.0),
            Number: unifiedgosdk.Pointer("143398"),
            OdometerIn: unifiedgosdk.Pointer[float64](7776.0),
            OdometerOut: unifiedgosdk.Pointer[float64](7776.0),
            OdometerUnit: shared.DmsRepairorderOdometerUnitMiles.ToPointer(),
            OpenedAt: types.MustNewTimeFromString("2025-02-24T13:44:27.506Z"),
            PartsAmount: unifiedgosdk.Pointer[float64](1680.8000000000002),
            PayType: shared.DmsRepairorderPayTypeWarranty.ToPointer(),
            PromisedAt: types.MustNewTimeFromString("2025-02-25T21:44:27.506Z"),
            PurchaseOrderNumber: unifiedgosdk.Pointer("182743"),
            Status: shared.DmsRepairorderStatusCompleted.ToPointer(),
            SubletAmount: unifiedgosdk.Pointer[float64](0.0),
            TagNumber: unifiedgosdk.Pointer("758"),
            TaxAmount: unifiedgosdk.Pointer[float64](117.66),
            TechnicianUserIds: []string{},
            TotalAmount: unifiedgosdk.Pointer[float64](3193.86),
            Totals: []shared.DmsRepairorderTotal{
                shared.DmsRepairorderTotal{
                    DiscountAmount: unifiedgosdk.Pointer[float64](0.0),
                    LaborAmount: unifiedgosdk.Pointer[float64](232.4),
                    PartsAmount: unifiedgosdk.Pointer[float64](574.1800000000001),
                    PayType: shared.DmsRepairorderTotalPayTypeCustomer.ToPointer(),
                    SubletAmount: unifiedgosdk.Pointer[float64](0.0),
                    TotalAmount: unifiedgosdk.Pointer[float64](806.58),
                },
                shared.DmsRepairorderTotal{
                    DiscountAmount: unifiedgosdk.Pointer[float64](0.0),
                    LaborAmount: unifiedgosdk.Pointer[float64](1128.0),
                    PartsAmount: unifiedgosdk.Pointer[float64](1106.6200000000001),
                    PayType: shared.DmsRepairorderTotalPayTypeWarranty.ToPointer(),
                    SubletAmount: unifiedgosdk.Pointer[float64](0.0),
                    TotalAmount: unifiedgosdk.Pointer[float64](2234.62),
                },
            },
            TransportType: shared.DmsRepairorderTransportTypeLoaner.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2025-12-20T13:43:23.294Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.DmsRepairorder != nil {
        switch res.DmsRepairorder.Mapped.Type {
            case shared.DmsRepairorderMappedTypeMapOfAny:
                // res.DmsRepairorder.Mapped.MapOfAny is populated
            case shared.DmsRepairorderMappedTypeStr:
                // res.DmsRepairorder.Mapped.Str is populated
            case shared.DmsRepairorderMappedTypeNumber:
                // res.DmsRepairorder.Mapped.Number is populated
            case shared.DmsRepairorderMappedTypeBoolean:
                // res.DmsRepairorder.Mapped.Boolean is populated
            case shared.DmsRepairorderMappedTypeArrayOfDmsRepairorder5:
                // res.DmsRepairorder.Mapped.ArrayOfDmsRepairorder5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.PatchDmsRepairorderRequest](../../pkg/models/operations/patchdmsrepairorderrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.PatchDmsRepairorderResponse](../../pkg/models/operations/patchdmsrepairorderresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateDmsRepairorder

Updates the DmsRepairorder identified by `id`. Provide the unified DmsRepairorder fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateDmsRepairorder" method="put" path="/dms/{connection_id}/repairorder/{id}" example="dms_repairorder" -->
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

    res, err := s.Repairorder.UpdateDmsRepairorder(ctx, operations.UpdateDmsRepairorderRequest{
        DmsRepairorder: shared.DmsRepairorder{
            BalanceAmount: unifiedgosdk.Pointer[float64](3193.86),
            CompletedAt: types.MustNewTimeFromString("2026-12-12T11:21:28.155Z"),
            CreatedAt: types.MustNewTimeFromString("2022-10-25T15:50:48.007Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            DiscountAmount: unifiedgosdk.Pointer[float64](0.0),
            EstimateAmount: unifiedgosdk.Pointer[float64](3264.0),
            ID: unifiedgosdk.Pointer("00eb15c7-bc73-4434-8269-e104793be720"),
            Jobs: []shared.DmsRepairorderJob{
                shared.DmsRepairorderJob{
                    ActualHours: unifiedgosdk.Pointer[float64](3.6),
                    Cause: unifiedgosdk.Pointer("Scheduled maintenance"),
                    Complaint: unifiedgosdk.Pointer("Due for service"),
                    Correction: unifiedgosdk.Pointer("Aufero cumque vicinus aptus assumenda quis aptus."),
                    ID: unifiedgosdk.Pointer("ee568359-dea8-49d7-9397-c13a58bef2ae"),
                    LaborAmount: unifiedgosdk.Pointer[float64](681.6),
                    Labors: []shared.DmsRepairorderLabor{
                        shared.DmsRepairorderLabor{
                            ID: unifiedgosdk.Pointer("2b459536-6fc1-45b3-869b-9f4fa2d66e1f"),
                            PayType: shared.DmsRepairorderLaborPayTypeWarranty.ToPointer(),
                            RateAmount: unifiedgosdk.Pointer[float64](213.0),
                            SoldHours: unifiedgosdk.Pointer[float64](3.2),
                            TechnicianUserIds: []string{},
                            TotalAmount: unifiedgosdk.Pointer[float64](681.6),
                        },
                    },
                    Name: unifiedgosdk.Pointer("Customer concern"),
                    Number: unifiedgosdk.Pointer("A"),
                    Parts: []shared.DmsPartline{},
                    PartsAmount: unifiedgosdk.Pointer[float64](0.0),
                    PayType: shared.DmsRepairorderJobPayTypeWarranty.ToPointer(),
                    SoldHours: unifiedgosdk.Pointer[float64](3.2),
                    Status: shared.DmsRepairorderJobStatusCompleted.ToPointer(),
                    TechnicianUserIds: []string{},
                    TotalAmount: unifiedgosdk.Pointer[float64](681.6),
                },
                shared.DmsRepairorderJob{
                    ActualHours: unifiedgosdk.Pointer[float64](3.0),
                    Cause: unifiedgosdk.Pointer("Worn brake pads"),
                    Complaint: unifiedgosdk.Pointer("Vibration at highway speed"),
                    Correction: unifiedgosdk.Pointer("Somnus avaritia utroque vulnero ullam ancilla."),
                    ID: unifiedgosdk.Pointer("08dfa9af-c60c-4696-8ac1-3c0544663b0d"),
                    LaborAmount: unifiedgosdk.Pointer[float64](446.4),
                    Labors: []shared.DmsRepairorderLabor{
                        shared.DmsRepairorderLabor{
                            ID: unifiedgosdk.Pointer("ec40e7c7-1997-473d-b639-4cc0724febf3"),
                            PayType: shared.DmsRepairorderLaborPayTypeWarranty.ToPointer(),
                            RateAmount: unifiedgosdk.Pointer[float64](144.0),
                            SoldHours: unifiedgosdk.Pointer[float64](3.1),
                            TechnicianUserIds: []string{},
                            TotalAmount: unifiedgosdk.Pointer[float64](446.4),
                        },
                    },
                    Name: unifiedgosdk.Pointer("Customer concern"),
                    Number: unifiedgosdk.Pointer("B"),
                    Parts: []shared.DmsPartline{
                        shared.DmsPartline{
                            ID: unifiedgosdk.Pointer("f613b553-a7d7-431a-8b8f-6c8c2cf17ed2"),
                            PayType: shared.DmsPartlinePayTypeWarranty.ToPointer(),
                            Quantity: unifiedgosdk.Pointer[float64](4.0),
                            QuantityOrdered: unifiedgosdk.Pointer[float64](4.0),
                            TotalAmount: unifiedgosdk.Pointer[float64](890.44),
                            UnitPriceAmount: unifiedgosdk.Pointer[float64](222.61),
                        },
                        shared.DmsPartline{
                            ID: unifiedgosdk.Pointer("60cfea36-a97a-4703-be4d-da8ceb51ad2c"),
                            PayType: shared.DmsPartlinePayTypeWarranty.ToPointer(),
                            Quantity: unifiedgosdk.Pointer[float64](2.0),
                            QuantityOrdered: unifiedgosdk.Pointer[float64](2.0),
                            TotalAmount: unifiedgosdk.Pointer[float64](216.18),
                            UnitPriceAmount: unifiedgosdk.Pointer[float64](108.09),
                        },
                    },
                    PartsAmount: unifiedgosdk.Pointer[float64](1106.6200000000001),
                    PayType: shared.DmsRepairorderJobPayTypeWarranty.ToPointer(),
                    SoldHours: unifiedgosdk.Pointer[float64](3.1),
                    Status: shared.DmsRepairorderJobStatusCompleted.ToPointer(),
                    TechnicianUserIds: []string{},
                    TotalAmount: unifiedgosdk.Pointer[float64](1553.02),
                },
                shared.DmsRepairorderJob{
                    ActualHours: unifiedgosdk.Pointer[float64](1.5),
                    Cause: unifiedgosdk.Pointer("Scheduled maintenance"),
                    Complaint: unifiedgosdk.Pointer("Noise when braking"),
                    Correction: unifiedgosdk.Pointer("Degero theca natus."),
                    ID: unifiedgosdk.Pointer("f5cc4e74-4d66-496e-aa92-9f201cd6a875"),
                    LaborAmount: unifiedgosdk.Pointer[float64](232.4),
                    Labors: []shared.DmsRepairorderLabor{
                        shared.DmsRepairorderLabor{
                            ID: unifiedgosdk.Pointer("aae898de-ba10-43e6-bec7-9cd8fc5ea3c3"),
                            PayType: shared.DmsRepairorderLaborPayTypeCustomer.ToPointer(),
                            RateAmount: unifiedgosdk.Pointer[float64](166.0),
                            SoldHours: unifiedgosdk.Pointer[float64](1.4),
                            TechnicianUserIds: []string{},
                            TotalAmount: unifiedgosdk.Pointer[float64](232.4),
                        },
                    },
                    Name: unifiedgosdk.Pointer("Customer concern"),
                    Number: unifiedgosdk.Pointer("C"),
                    Parts: []shared.DmsPartline{
                        shared.DmsPartline{
                            ID: unifiedgosdk.Pointer("caa5c893-c384-4abd-975d-dbf94581dbbd"),
                            PayType: shared.DmsPartlinePayTypeCustomer.ToPointer(),
                            Quantity: unifiedgosdk.Pointer[float64](1.0),
                            QuantityOrdered: unifiedgosdk.Pointer[float64](1.0),
                            TotalAmount: unifiedgosdk.Pointer[float64](216.02),
                            UnitPriceAmount: unifiedgosdk.Pointer[float64](216.02),
                        },
                        shared.DmsPartline{
                            ID: unifiedgosdk.Pointer("7ee30165-c6fd-4846-95ff-489379395fc0"),
                            PayType: shared.DmsPartlinePayTypeCustomer.ToPointer(),
                            Quantity: unifiedgosdk.Pointer[float64](2.0),
                            QuantityOrdered: unifiedgosdk.Pointer[float64](2.0),
                            TotalAmount: unifiedgosdk.Pointer[float64](358.16),
                            UnitPriceAmount: unifiedgosdk.Pointer[float64](179.08),
                        },
                    },
                    PartsAmount: unifiedgosdk.Pointer[float64](574.1800000000001),
                    PayType: shared.DmsRepairorderJobPayTypeCustomer.ToPointer(),
                    SoldHours: unifiedgosdk.Pointer[float64](1.4),
                    Status: shared.DmsRepairorderJobStatusCompleted.ToPointer(),
                    TechnicianUserIds: []string{},
                    TotalAmount: unifiedgosdk.Pointer[float64](806.58),
                },
            },
            LaborAmount: unifiedgosdk.Pointer[float64](1360.4),
            Metadata: []shared.DmsMetadata{},
            MiscAmount: unifiedgosdk.Pointer[float64](35.0),
            Number: unifiedgosdk.Pointer("143398"),
            OdometerIn: unifiedgosdk.Pointer[float64](7776.0),
            OdometerOut: unifiedgosdk.Pointer[float64](7776.0),
            OdometerUnit: shared.DmsRepairorderOdometerUnitMiles.ToPointer(),
            OpenedAt: types.MustNewTimeFromString("2025-02-24T13:44:27.506Z"),
            PartsAmount: unifiedgosdk.Pointer[float64](1680.8000000000002),
            PayType: shared.DmsRepairorderPayTypeWarranty.ToPointer(),
            PromisedAt: types.MustNewTimeFromString("2025-02-25T21:44:27.506Z"),
            PurchaseOrderNumber: unifiedgosdk.Pointer("182743"),
            Status: shared.DmsRepairorderStatusCompleted.ToPointer(),
            SubletAmount: unifiedgosdk.Pointer[float64](0.0),
            TagNumber: unifiedgosdk.Pointer("758"),
            TaxAmount: unifiedgosdk.Pointer[float64](117.66),
            TechnicianUserIds: []string{},
            TotalAmount: unifiedgosdk.Pointer[float64](3193.86),
            Totals: []shared.DmsRepairorderTotal{
                shared.DmsRepairorderTotal{
                    DiscountAmount: unifiedgosdk.Pointer[float64](0.0),
                    LaborAmount: unifiedgosdk.Pointer[float64](232.4),
                    PartsAmount: unifiedgosdk.Pointer[float64](574.1800000000001),
                    PayType: shared.DmsRepairorderTotalPayTypeCustomer.ToPointer(),
                    SubletAmount: unifiedgosdk.Pointer[float64](0.0),
                    TotalAmount: unifiedgosdk.Pointer[float64](806.58),
                },
                shared.DmsRepairorderTotal{
                    DiscountAmount: unifiedgosdk.Pointer[float64](0.0),
                    LaborAmount: unifiedgosdk.Pointer[float64](1128.0),
                    PartsAmount: unifiedgosdk.Pointer[float64](1106.6200000000001),
                    PayType: shared.DmsRepairorderTotalPayTypeWarranty.ToPointer(),
                    SubletAmount: unifiedgosdk.Pointer[float64](0.0),
                    TotalAmount: unifiedgosdk.Pointer[float64](2234.62),
                },
            },
            TransportType: shared.DmsRepairorderTransportTypeLoaner.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2025-12-20T13:43:23.294Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.DmsRepairorder != nil {
        switch res.DmsRepairorder.Mapped.Type {
            case shared.DmsRepairorderMappedTypeMapOfAny:
                // res.DmsRepairorder.Mapped.MapOfAny is populated
            case shared.DmsRepairorderMappedTypeStr:
                // res.DmsRepairorder.Mapped.Str is populated
            case shared.DmsRepairorderMappedTypeNumber:
                // res.DmsRepairorder.Mapped.Number is populated
            case shared.DmsRepairorderMappedTypeBoolean:
                // res.DmsRepairorder.Mapped.Boolean is populated
            case shared.DmsRepairorderMappedTypeArrayOfDmsRepairorder5:
                // res.DmsRepairorder.Mapped.ArrayOfDmsRepairorder5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.UpdateDmsRepairorderRequest](../../pkg/models/operations/updatedmsrepairorderrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.UpdateDmsRepairorderResponse](../../pkg/models/operations/updatedmsrepairorderresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |