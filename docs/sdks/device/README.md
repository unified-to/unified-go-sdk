# Device

## Overview

### Available Operations

* [CreateHrisDevice](#createhrisdevice) - Create a device
* [GetHrisDevice](#gethrisdevice) - Retrieve a device
* [ListHrisDevices](#listhrisdevices) - List all devices
* [PatchHrisDevice](#patchhrisdevice) - Update a device
* [RemoveHrisDevice](#removehrisdevice) - Remove a device
* [UpdateHrisDevice](#updatehrisdevice) - Update a device

## CreateHrisDevice

Creates a HrisDevice. Provide the unified HrisDevice fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created HrisDevice.

### Example Usage

<!-- UsageSnippet language="go" operationID="createHrisDevice" method="post" path="/hris/{connection_id}/device" example="hris_device" -->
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

    res, err := s.Device.CreateHrisDevice(ctx, operations.CreateHrisDeviceRequest{
        HrisDevice: shared.HrisDevice{
            AdminUserIds: []string{},
            AssetTag: unifiedgosdk.Pointer("acaaoWiyjn"),
            CreatedAt: types.MustNewTimeFromString("2019-04-04T17:11:40.322Z"),
            HasAntivirus: unifiedgosdk.Pointer(true),
            HasFirewall: unifiedgosdk.Pointer(true),
            HasHdEncrypted: unifiedgosdk.Pointer(true),
            HasPasswordManager: unifiedgosdk.Pointer(true),
            HasScreenlock: unifiedgosdk.Pointer(false),
            ID: unifiedgosdk.Pointer("82910b36-9efe-48cf-8d7f-97923ef0443c"),
            IsMissing: unifiedgosdk.Pointer(false),
            Manufacturer: unifiedgosdk.Pointer("Erdman - Huels"),
            Metadata: []shared.HrisMetadata{},
            Model: unifiedgosdk.Pointer("Ergonomic"),
            Name: unifiedgosdk.Pointer("nedra-laptop"),
            Os: unifiedgosdk.Pointer("program"),
            OsVersion: unifiedgosdk.Pointer("4.14.16"),
            UpdatedAt: types.MustNewTimeFromString("2023-07-14T05:45:32.890Z"),
            Version: unifiedgosdk.Pointer("2.15.16"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.HrisDevice != nil {
        switch res.HrisDevice.Mapped.Type {
            case shared.HrisDeviceMappedTypeMapOfAny:
                // res.HrisDevice.Mapped.MapOfAny is populated
            case shared.HrisDeviceMappedTypeStr:
                // res.HrisDevice.Mapped.Str is populated
            case shared.HrisDeviceMappedTypeNumber:
                // res.HrisDevice.Mapped.Number is populated
            case shared.HrisDeviceMappedTypeBoolean:
                // res.HrisDevice.Mapped.Boolean is populated
            case shared.HrisDeviceMappedTypeArrayOfHrisDevice5:
                // res.HrisDevice.Mapped.ArrayOfHrisDevice5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.CreateHrisDeviceRequest](../../pkg/models/operations/createhrisdevicerequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.CreateHrisDeviceResponse](../../pkg/models/operations/createhrisdeviceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetHrisDevice

Retrieves a single HrisDevice by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getHrisDevice" method="get" path="/hris/{connection_id}/device/{id}" -->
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

    res, err := s.Device.GetHrisDevice(ctx, operations.GetHrisDeviceRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.HrisDevice != nil {
        switch res.HrisDevice.Mapped.Type {
            case shared.HrisDeviceMappedTypeMapOfAny:
                // res.HrisDevice.Mapped.MapOfAny is populated
            case shared.HrisDeviceMappedTypeStr:
                // res.HrisDevice.Mapped.Str is populated
            case shared.HrisDeviceMappedTypeNumber:
                // res.HrisDevice.Mapped.Number is populated
            case shared.HrisDeviceMappedTypeBoolean:
                // res.HrisDevice.Mapped.Boolean is populated
            case shared.HrisDeviceMappedTypeArrayOfHrisDevice5:
                // res.HrisDevice.Mapped.ArrayOfHrisDevice5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `ctx`                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                  | :heavy_check_mark:                                                                     | The context to use for the request.                                                    |
| `request`                                                                              | [operations.GetHrisDeviceRequest](../../pkg/models/operations/gethrisdevicerequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `opts`                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                           | :heavy_minus_sign:                                                                     | The options for this request.                                                          |

### Response

**[*operations.GetHrisDeviceResponse](../../pkg/models/operations/gethrisdeviceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListHrisDevices

Returns a list of HrisDevices. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listHrisDevices" method="get" path="/hris/{connection_id}/device" -->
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

    res, err := s.Device.ListHrisDevices(ctx, operations.ListHrisDevicesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.HrisDevices != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.ListHrisDevicesRequest](../../pkg/models/operations/listhrisdevicesrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.ListHrisDevicesResponse](../../pkg/models/operations/listhrisdevicesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchHrisDevice

Updates the HrisDevice identified by `id`. Provide the unified HrisDevice fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchHrisDevice" method="patch" path="/hris/{connection_id}/device/{id}" example="hris_device" -->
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

    res, err := s.Device.PatchHrisDevice(ctx, operations.PatchHrisDeviceRequest{
        HrisDevice: shared.HrisDevice{
            AdminUserIds: []string{},
            AssetTag: unifiedgosdk.Pointer("acaaoWiyjn"),
            CreatedAt: types.MustNewTimeFromString("2019-04-04T17:11:40.322Z"),
            HasAntivirus: unifiedgosdk.Pointer(true),
            HasFirewall: unifiedgosdk.Pointer(true),
            HasHdEncrypted: unifiedgosdk.Pointer(true),
            HasPasswordManager: unifiedgosdk.Pointer(true),
            HasScreenlock: unifiedgosdk.Pointer(false),
            ID: unifiedgosdk.Pointer("399aa006-3624-4722-b74c-208bedebb826"),
            IsMissing: unifiedgosdk.Pointer(false),
            Manufacturer: unifiedgosdk.Pointer("Erdman - Huels"),
            Metadata: []shared.HrisMetadata{},
            Model: unifiedgosdk.Pointer("Ergonomic"),
            Name: unifiedgosdk.Pointer("nedra-laptop"),
            Os: unifiedgosdk.Pointer("program"),
            OsVersion: unifiedgosdk.Pointer("4.14.16"),
            UpdatedAt: types.MustNewTimeFromString("2023-07-14T05:45:32.893Z"),
            Version: unifiedgosdk.Pointer("2.15.16"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.HrisDevice != nil {
        switch res.HrisDevice.Mapped.Type {
            case shared.HrisDeviceMappedTypeMapOfAny:
                // res.HrisDevice.Mapped.MapOfAny is populated
            case shared.HrisDeviceMappedTypeStr:
                // res.HrisDevice.Mapped.Str is populated
            case shared.HrisDeviceMappedTypeNumber:
                // res.HrisDevice.Mapped.Number is populated
            case shared.HrisDeviceMappedTypeBoolean:
                // res.HrisDevice.Mapped.Boolean is populated
            case shared.HrisDeviceMappedTypeArrayOfHrisDevice5:
                // res.HrisDevice.Mapped.ArrayOfHrisDevice5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.PatchHrisDeviceRequest](../../pkg/models/operations/patchhrisdevicerequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.PatchHrisDeviceResponse](../../pkg/models/operations/patchhrisdeviceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveHrisDevice

Deletes the HrisDevice identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeHrisDevice" method="delete" path="/hris/{connection_id}/device/{id}" -->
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

    res, err := s.Device.RemoveHrisDevice(ctx, operations.RemoveHrisDeviceRequest{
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

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.RemoveHrisDeviceRequest](../../pkg/models/operations/removehrisdevicerequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.RemoveHrisDeviceResponse](../../pkg/models/operations/removehrisdeviceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateHrisDevice

Updates the HrisDevice identified by `id`. Provide the unified HrisDevice fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateHrisDevice" method="put" path="/hris/{connection_id}/device/{id}" example="hris_device" -->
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

    res, err := s.Device.UpdateHrisDevice(ctx, operations.UpdateHrisDeviceRequest{
        HrisDevice: shared.HrisDevice{
            AdminUserIds: []string{},
            AssetTag: unifiedgosdk.Pointer("acaaoWiyjn"),
            CreatedAt: types.MustNewTimeFromString("2019-04-04T17:11:40.322Z"),
            HasAntivirus: unifiedgosdk.Pointer(true),
            HasFirewall: unifiedgosdk.Pointer(true),
            HasHdEncrypted: unifiedgosdk.Pointer(true),
            HasPasswordManager: unifiedgosdk.Pointer(true),
            HasScreenlock: unifiedgosdk.Pointer(false),
            ID: unifiedgosdk.Pointer("399aa006-3624-4722-b74c-208bedebb826"),
            IsMissing: unifiedgosdk.Pointer(false),
            Manufacturer: unifiedgosdk.Pointer("Erdman - Huels"),
            Metadata: []shared.HrisMetadata{},
            Model: unifiedgosdk.Pointer("Ergonomic"),
            Name: unifiedgosdk.Pointer("nedra-laptop"),
            Os: unifiedgosdk.Pointer("program"),
            OsVersion: unifiedgosdk.Pointer("4.14.16"),
            UpdatedAt: types.MustNewTimeFromString("2023-07-14T05:45:32.893Z"),
            Version: unifiedgosdk.Pointer("2.15.16"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.HrisDevice != nil {
        switch res.HrisDevice.Mapped.Type {
            case shared.HrisDeviceMappedTypeMapOfAny:
                // res.HrisDevice.Mapped.MapOfAny is populated
            case shared.HrisDeviceMappedTypeStr:
                // res.HrisDevice.Mapped.Str is populated
            case shared.HrisDeviceMappedTypeNumber:
                // res.HrisDevice.Mapped.Number is populated
            case shared.HrisDeviceMappedTypeBoolean:
                // res.HrisDevice.Mapped.Boolean is populated
            case shared.HrisDeviceMappedTypeArrayOfHrisDevice5:
                // res.HrisDevice.Mapped.ArrayOfHrisDevice5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.UpdateHrisDeviceRequest](../../pkg/models/operations/updatehrisdevicerequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.UpdateHrisDeviceResponse](../../pkg/models/operations/updatehrisdeviceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |