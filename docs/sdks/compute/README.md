# Compute

## Overview

### Available Operations

* [CreateComputeDeployment](#createcomputedeployment) - Create a deployment
* [CreateComputeDomain](#createcomputedomain) - Create a domain
* [CreateComputeEnvvar](#createcomputeenvvar) - Create an envvar
* [CreateComputeInstance](#createcomputeinstance) - Create an instance
* [CreateComputeKey](#createcomputekey) - Create a key
* [CreateComputeService](#createcomputeservice) - Create a service
* [CreateComputeSnapshot](#createcomputesnapshot) - Create a snapshot
* [CreateComputeTemplate](#createcomputetemplate) - Create a template
* [CreateComputeVolume](#createcomputevolume) - Create a volume
* [GetComputeDeployment](#getcomputedeployment) - Retrieve a deployment
* [GetComputeDomain](#getcomputedomain) - Retrieve a domain
* [GetComputeEnvvar](#getcomputeenvvar) - Retrieve an envvar
* [GetComputeGputype](#getcomputegputype) - Retrieve a gputype
* [GetComputeInstance](#getcomputeinstance) - Retrieve an instance
* [GetComputeKey](#getcomputekey) - Retrieve a key
* [GetComputeRegion](#getcomputeregion) - Retrieve a region
* [GetComputeService](#getcomputeservice) - Retrieve a service
* [GetComputeSnapshot](#getcomputesnapshot) - Retrieve a snapshot
* [GetComputeTemplate](#getcomputetemplate) - Retrieve a template
* [GetComputeVolume](#getcomputevolume) - Retrieve a volume
* [ListComputeDeployments](#listcomputedeployments) - List all deployments
* [ListComputeDomains](#listcomputedomains) - List all domains
* [ListComputeEnvvars](#listcomputeenvvars) - List all envvars
* [ListComputeGputypes](#listcomputegputypes) - List all gputypes
* [ListComputeInstances](#listcomputeinstances) - List all instances
* [ListComputeKeys](#listcomputekeys) - List all keys
* [ListComputeRegions](#listcomputeregions) - List all regions
* [ListComputeServices](#listcomputeservices) - List all services
* [ListComputeSnapshots](#listcomputesnapshots) - List all snapshots
* [ListComputeTemplates](#listcomputetemplates) - List all templates
* [ListComputeUsages](#listcomputeusages) - List all usages
* [ListComputeVolumes](#listcomputevolumes) - List all volumes
* [PatchComputeDeployment](#patchcomputedeployment) - Update a deployment
* [PatchComputeDomain](#patchcomputedomain) - Update a domain
* [PatchComputeEnvvar](#patchcomputeenvvar) - Update an envvar
* [PatchComputeInstance](#patchcomputeinstance) - Update an instance
* [PatchComputeKey](#patchcomputekey) - Update a key
* [PatchComputeService](#patchcomputeservice) - Update a service
* [PatchComputeSnapshot](#patchcomputesnapshot) - Update a snapshot
* [PatchComputeTemplate](#patchcomputetemplate) - Update a template
* [PatchComputeVolume](#patchcomputevolume) - Update a volume
* [RemoveComputeDeployment](#removecomputedeployment) - Remove a deployment
* [RemoveComputeDomain](#removecomputedomain) - Remove a domain
* [RemoveComputeEnvvar](#removecomputeenvvar) - Remove an envvar
* [RemoveComputeInstance](#removecomputeinstance) - Remove an instance
* [RemoveComputeKey](#removecomputekey) - Remove a key
* [RemoveComputeService](#removecomputeservice) - Remove a service
* [RemoveComputeSnapshot](#removecomputesnapshot) - Remove a snapshot
* [RemoveComputeTemplate](#removecomputetemplate) - Remove a template
* [RemoveComputeVolume](#removecomputevolume) - Remove a volume
* [UpdateComputeDeployment](#updatecomputedeployment) - Update a deployment
* [UpdateComputeDomain](#updatecomputedomain) - Update a domain
* [UpdateComputeEnvvar](#updatecomputeenvvar) - Update an envvar
* [UpdateComputeInstance](#updatecomputeinstance) - Update an instance
* [UpdateComputeKey](#updatecomputekey) - Update a key
* [UpdateComputeService](#updatecomputeservice) - Update a service
* [UpdateComputeSnapshot](#updatecomputesnapshot) - Update a snapshot
* [UpdateComputeTemplate](#updatecomputetemplate) - Update a template
* [UpdateComputeVolume](#updatecomputevolume) - Update a volume

## CreateComputeDeployment

Creates a ComputeDeployment. Provide the unified ComputeDeployment fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created ComputeDeployment.

### Example Usage

<!-- UsageSnippet language="go" operationID="createComputeDeployment" method="post" path="/compute/{connection_id}/deployment" example="compute_deployment" -->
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

    res, err := s.Compute.CreateComputeDeployment(ctx, operations.CreateComputeDeploymentRequest{
        ComputeDeployment: shared.ComputeDeployment{
            Branch: unifiedgosdk.Pointer("develop"),
            CommitIdentifier: unifiedgosdk.Pointer("fe54eefd8fea670bea6d58b4b15d406c4b02b7aa"),
            CommitMessage: unifiedgosdk.Pointer("transmit auxiliary microchip"),
            CreatedAt: types.MustNewTimeFromString("2022-06-07T03:52:04.613Z"),
            Environment: shared.EnvironmentPreview.ToPointer(),
            FinishedAt: types.MustNewTimeFromString("2025-10-17T06:57:59.088Z"),
            ID: unifiedgosdk.Pointer("6a8e5932-0265-4474-82f7-8f988833fa81"),
            Metadata: []shared.ComputeMetadata{},
            StartedAt: types.MustNewTimeFromString("2025-05-23T03:26:43.971Z"),
            Status: shared.ComputeDeploymentStatusLive.ToPointer(),
            Trigger: shared.TriggerAPI.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-04-25T23:14:41.123Z"),
            URL: unifiedgosdk.Pointer("https://dismal-creature.info"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeDeployment != nil {
        switch res.ComputeDeployment.Mapped.Type {
            case shared.ComputeDeploymentMappedTypeMapOfAny:
                // res.ComputeDeployment.Mapped.MapOfAny is populated
            case shared.ComputeDeploymentMappedTypeStr:
                // res.ComputeDeployment.Mapped.Str is populated
            case shared.ComputeDeploymentMappedTypeNumber:
                // res.ComputeDeployment.Mapped.Number is populated
            case shared.ComputeDeploymentMappedTypeBoolean:
                // res.ComputeDeployment.Mapped.Boolean is populated
            case shared.ComputeDeploymentMappedTypeArrayOfComputeDeployment5:
                // res.ComputeDeployment.Mapped.ArrayOfComputeDeployment5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                      | :heavy_check_mark:                                                                                         | The context to use for the request.                                                                        |
| `request`                                                                                                  | [operations.CreateComputeDeploymentRequest](../../pkg/models/operations/createcomputedeploymentrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.CreateComputeDeploymentResponse](../../pkg/models/operations/createcomputedeploymentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreateComputeDomain

Creates a ComputeDomain. Provide the unified ComputeDomain fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created ComputeDomain.

### Example Usage

<!-- UsageSnippet language="go" operationID="createComputeDomain" method="post" path="/compute/{connection_id}/domain" example="compute_domain" -->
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

    res, err := s.Compute.CreateComputeDomain(ctx, operations.CreateComputeDomainRequest{
        ComputeDomain: shared.ComputeDomain{
            CreatedAt: types.MustNewTimeFromString("2019-11-22T16:38:26.009Z"),
            ID: unifiedgosdk.Pointer("c045a4a3-cd41-4dca-a363-dc58834e5914"),
            IsPrimary: unifiedgosdk.Pointer(false),
            Metadata: []shared.ComputeMetadata{},
            Name: unifiedgosdk.Pointer("steel-hovercraft.humiliating-lender.com"),
            Status: shared.ComputeDomainStatusPending.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2023-12-11T06:22:26.054Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeDomain != nil {
        switch res.ComputeDomain.Mapped.Type {
            case shared.ComputeDomainMappedTypeMapOfAny:
                // res.ComputeDomain.Mapped.MapOfAny is populated
            case shared.ComputeDomainMappedTypeStr:
                // res.ComputeDomain.Mapped.Str is populated
            case shared.ComputeDomainMappedTypeNumber:
                // res.ComputeDomain.Mapped.Number is populated
            case shared.ComputeDomainMappedTypeBoolean:
                // res.ComputeDomain.Mapped.Boolean is populated
            case shared.ComputeDomainMappedTypeArrayOfComputeDomain5:
                // res.ComputeDomain.Mapped.ArrayOfComputeDomain5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.CreateComputeDomainRequest](../../pkg/models/operations/createcomputedomainrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.CreateComputeDomainResponse](../../pkg/models/operations/createcomputedomainresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreateComputeEnvvar

Creates a ComputeEnvvar. Provide the unified ComputeEnvvar fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created ComputeEnvvar.

### Example Usage

<!-- UsageSnippet language="go" operationID="createComputeEnvvar" method="post" path="/compute/{connection_id}/envvar" example="compute_envvar" -->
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

    res, err := s.Compute.CreateComputeEnvvar(ctx, operations.CreateComputeEnvvarRequest{
        ComputeEnvvar: shared.ComputeEnvvar{
            CreatedAt: types.MustNewTimeFromString("2021-08-16T07:52:27.306Z"),
            Environments: []shared.PropertyComputeEnvvarEnvironments{
                shared.PropertyComputeEnvvarEnvironmentsPreview,
            },
            ID: unifiedgosdk.Pointer("2e8b4822-252e-48b1-80ab-944fc4e8c4d3"),
            IsSecret: unifiedgosdk.Pointer(true),
            Metadata: []shared.ComputeMetadata{},
            Name: unifiedgosdk.Pointer("CLAMO_TOLLO"),
            UpdatedAt: types.MustNewTimeFromString("2025-08-21T22:58:42.890Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeEnvvar != nil {
        switch res.ComputeEnvvar.Mapped.Type {
            case shared.ComputeEnvvarMappedTypeMapOfAny:
                // res.ComputeEnvvar.Mapped.MapOfAny is populated
            case shared.ComputeEnvvarMappedTypeStr:
                // res.ComputeEnvvar.Mapped.Str is populated
            case shared.ComputeEnvvarMappedTypeNumber:
                // res.ComputeEnvvar.Mapped.Number is populated
            case shared.ComputeEnvvarMappedTypeBoolean:
                // res.ComputeEnvvar.Mapped.Boolean is populated
            case shared.ComputeEnvvarMappedTypeArrayOfComputeEnvvar5:
                // res.ComputeEnvvar.Mapped.ArrayOfComputeEnvvar5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.CreateComputeEnvvarRequest](../../pkg/models/operations/createcomputeenvvarrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.CreateComputeEnvvarResponse](../../pkg/models/operations/createcomputeenvvarresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreateComputeInstance

Creates a ComputeInstance. Provide the unified ComputeInstance fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created ComputeInstance.

### Example Usage

<!-- UsageSnippet language="go" operationID="createComputeInstance" method="post" path="/compute/{connection_id}/instance" example="compute_instance" -->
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

    res, err := s.Compute.CreateComputeInstance(ctx, operations.CreateComputeInstanceRequest{
        ComputeInstance: shared.ComputeInstance{
            AllowedActions: []shared.PropertyComputeInstanceAllowedActions{
                shared.PropertyComputeInstanceAllowedActionsTerminate,
            },
            Architecture: shared.ComputeInstanceArchitectureOther.ToPointer(),
            CPUCount: unifiedgosdk.Pointer[float64](8.0),
            CreatedAt: types.MustNewTimeFromString("2022-10-07T14:18:53.874Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            DiskMb: unifiedgosdk.Pointer[float64](1024000.0),
            Endpoints: []shared.ComputeEndpoint{
                shared.ComputeEndpoint{
                    IsAuthRequired: unifiedgosdk.Pointer(true),
                    Port: unifiedgosdk.Pointer[float64](8080.0),
                    Protocol: shared.ProtocolHTTPS.ToPointer(),
                    URL: unifiedgosdk.Pointer("https://equatorial-fog.net/"),
                },
            },
            GpuCount: unifiedgosdk.Pointer[float64](0.0),
            HasInternetAccess: unifiedgosdk.Pointer(true),
            ID: unifiedgosdk.Pointer("3ce5060c-5257-41d2-a2a3-123dc09faeee"),
            Image: unifiedgosdk.Pointer("ubuntu:24.04"),
            Market: shared.MarketSpot.ToPointer(),
            MemoryMb: unifiedgosdk.Pointer[float64](2048.0),
            Metadata: []shared.ComputeMetadata{},
            Name: unifiedgosdk.Pointer("optical-microchip"),
            OnIdle: shared.OnIdleTerminate.ToPointer(),
            PriceAmount: unifiedgosdk.Pointer[float64](24.90336107776966),
            PriceUnit: shared.PriceUnitPerInstanceHour.ToPointer(),
            ProjectIdentifier: unifiedgosdk.Pointer("7sg547Kriv"),
            SSH: &shared.PropertyComputeInstanceSSH{
                Host: unifiedgosdk.Pointer("206.84.216.197"),
                Port: unifiedgosdk.Pointer[float64](22.0),
                Username: unifiedgosdk.Pointer("root"),
            },
            StartedAt: types.MustNewTimeFromString("2025-05-03T02:42:40.808Z"),
            Status: shared.ComputeInstanceStatusError.ToPointer(),
            StatusReason: unifiedgosdk.Pointer("Alioqui reiciendis arca."),
            Type: shared.ComputeInstanceTypeBaremetal.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2025-07-30T02:34:56.934Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeInstance != nil {
        switch res.ComputeInstance.Mapped.Type {
            case shared.ComputeInstanceMappedTypeMapOfAny:
                // res.ComputeInstance.Mapped.MapOfAny is populated
            case shared.ComputeInstanceMappedTypeStr:
                // res.ComputeInstance.Mapped.Str is populated
            case shared.ComputeInstanceMappedTypeNumber:
                // res.ComputeInstance.Mapped.Number is populated
            case shared.ComputeInstanceMappedTypeBoolean:
                // res.ComputeInstance.Mapped.Boolean is populated
            case shared.ComputeInstanceMappedTypeArrayOfComputeInstance5:
                // res.ComputeInstance.Mapped.ArrayOfComputeInstance5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.CreateComputeInstanceRequest](../../pkg/models/operations/createcomputeinstancerequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.CreateComputeInstanceResponse](../../pkg/models/operations/createcomputeinstanceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreateComputeKey

Creates a ComputeKey. Provide the unified ComputeKey fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created ComputeKey.

### Example Usage

<!-- UsageSnippet language="go" operationID="createComputeKey" method="post" path="/compute/{connection_id}/key" example="compute_key" -->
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

    res, err := s.Compute.CreateComputeKey(ctx, operations.CreateComputeKeyRequest{
        ComputeKey: shared.ComputeKey{
            CreatedAt: types.MustNewTimeFromString("2023-08-19T14:31:46.492Z"),
            ID: unifiedgosdk.Pointer("2919266d-7202-4c7a-adf0-f068c510e17f"),
            Metadata: []shared.ComputeMetadata{},
            Name: unifiedgosdk.Pointer("huels-secret"),
            Type: shared.ComputeKeyTypeSecret.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-10-30T12:55:57.289Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeKey != nil {
        switch res.ComputeKey.Mapped.Type {
            case shared.ComputeKeyMappedTypeMapOfAny:
                // res.ComputeKey.Mapped.MapOfAny is populated
            case shared.ComputeKeyMappedTypeStr:
                // res.ComputeKey.Mapped.Str is populated
            case shared.ComputeKeyMappedTypeNumber:
                // res.ComputeKey.Mapped.Number is populated
            case shared.ComputeKeyMappedTypeBoolean:
                // res.ComputeKey.Mapped.Boolean is populated
            case shared.ComputeKeyMappedTypeArrayOfComputeKey5:
                // res.ComputeKey.Mapped.ArrayOfComputeKey5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.CreateComputeKeyRequest](../../pkg/models/operations/createcomputekeyrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.CreateComputeKeyResponse](../../pkg/models/operations/createcomputekeyresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreateComputeService

Creates a ComputeService. Provide the unified ComputeService fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created ComputeService.

### Example Usage

<!-- UsageSnippet language="go" operationID="createComputeService" method="post" path="/compute/{connection_id}/service" example="compute_service" -->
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

    res, err := s.Compute.CreateComputeService(ctx, operations.CreateComputeServiceRequest{
        ComputeService: shared.ComputeService{
            Branch: unifiedgosdk.Pointer("main"),
            BuildCommand: unifiedgosdk.Pointer("npm run build"),
            CreatedAt: types.MustNewTimeFromString("2023-10-04T02:06:29.391Z"),
            ID: unifiedgosdk.Pointer("ae8277bc-2885-4c6c-920d-90c4bed9bc0f"),
            InstanceCount: unifiedgosdk.Pointer[float64](6.0),
            MaxInstanceCount: unifiedgosdk.Pointer[float64](6.0),
            Metadata: []shared.ComputeMetadata{},
            MinInstanceCount: unifiedgosdk.Pointer[float64](1.0),
            Name: unifiedgosdk.Pointer("infatuated-operating"),
            ProjectIdentifier: unifiedgosdk.Pointer("vPfiw4BdJh"),
            RepoURL: unifiedgosdk.Pointer("https://github.com/Alexie.Bartoletti/infatuated-operating"),
            Runtime: unifiedgosdk.Pointer("python"),
            Status: shared.ComputeServiceStatusSuspended.ToPointer(),
            Type: shared.ComputeServiceTypeOther.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2025-05-07T03:55:00.090Z"),
            URL: unifiedgosdk.Pointer("https://infatuated-operating.warlike-publication.name"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeService != nil {
        switch res.ComputeService.Mapped.Type {
            case shared.ComputeServiceMappedTypeMapOfAny:
                // res.ComputeService.Mapped.MapOfAny is populated
            case shared.ComputeServiceMappedTypeStr:
                // res.ComputeService.Mapped.Str is populated
            case shared.ComputeServiceMappedTypeNumber:
                // res.ComputeService.Mapped.Number is populated
            case shared.ComputeServiceMappedTypeBoolean:
                // res.ComputeService.Mapped.Boolean is populated
            case shared.ComputeServiceMappedTypeArrayOfComputeService5:
                // res.ComputeService.Mapped.ArrayOfComputeService5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.CreateComputeServiceRequest](../../pkg/models/operations/createcomputeservicerequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.CreateComputeServiceResponse](../../pkg/models/operations/createcomputeserviceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreateComputeSnapshot

Creates a ComputeSnapshot. Provide the unified ComputeSnapshot fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created ComputeSnapshot.

### Example Usage

<!-- UsageSnippet language="go" operationID="createComputeSnapshot" method="post" path="/compute/{connection_id}/snapshot" example="compute_snapshot" -->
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

    res, err := s.Compute.CreateComputeSnapshot(ctx, operations.CreateComputeSnapshotRequest{
        ComputeSnapshot: shared.ComputeSnapshot{
            CreatedAt: types.MustNewTimeFromString("2021-09-24T14:40:06.110Z"),
            ID: unifiedgosdk.Pointer("1948e0f6-fb41-4e12-b74f-6dd9c9654fbd"),
            Metadata: []shared.ComputeMetadata{},
            Name: unifiedgosdk.Pointer("snap-cito"),
            SizeMb: unifiedgosdk.Pointer[float64](169984.0),
            Status: shared.ComputeSnapshotStatusDeleting.ToPointer(),
            Type: shared.ComputeSnapshotTypeDisk.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-05-28T12:19:16.252Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeSnapshot != nil {
        switch res.ComputeSnapshot.Mapped.Type {
            case shared.ComputeSnapshotMappedTypeMapOfAny:
                // res.ComputeSnapshot.Mapped.MapOfAny is populated
            case shared.ComputeSnapshotMappedTypeStr:
                // res.ComputeSnapshot.Mapped.Str is populated
            case shared.ComputeSnapshotMappedTypeNumber:
                // res.ComputeSnapshot.Mapped.Number is populated
            case shared.ComputeSnapshotMappedTypeBoolean:
                // res.ComputeSnapshot.Mapped.Boolean is populated
            case shared.ComputeSnapshotMappedTypeArrayOfComputeSnapshot5:
                // res.ComputeSnapshot.Mapped.ArrayOfComputeSnapshot5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.CreateComputeSnapshotRequest](../../pkg/models/operations/createcomputesnapshotrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.CreateComputeSnapshotResponse](../../pkg/models/operations/createcomputesnapshotresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreateComputeTemplate

Creates a ComputeTemplate. Provide the unified ComputeTemplate fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created ComputeTemplate.

### Example Usage

<!-- UsageSnippet language="go" operationID="createComputeTemplate" method="post" path="/compute/{connection_id}/template" example="compute_template" -->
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

    res, err := s.Compute.CreateComputeTemplate(ctx, operations.CreateComputeTemplateRequest{
        ComputeTemplate: shared.ComputeTemplate{
            CPUCount: unifiedgosdk.Pointer[float64](4.0),
            CreatedAt: types.MustNewTimeFromString("2023-02-23T03:28:59.864Z"),
            DiskMb: unifiedgosdk.Pointer[float64](10240.0),
            Dockerfile: unifiedgosdk.Pointer("FROM ubuntu:24.04\nRUN apt-get update"),
            GpuCount: unifiedgosdk.Pointer[float64](2.0),
            GpuModel: shared.ComputeTemplateGpuModelNvidiaGh200.ToPointer(),
            ID: unifiedgosdk.Pointer("1545714d-8ce8-4426-b7b0-d6bb782d8497"),
            Image: unifiedgosdk.Pointer("jaunty-tarragon/demum:5.2"),
            IsPublic: unifiedgosdk.Pointer(false),
            LastUsedAt: types.MustNewTimeFromString("2026-05-18T07:40:28.857Z"),
            MemoryMb: unifiedgosdk.Pointer[float64](8192.0),
            Metadata: []shared.ComputeMetadata{},
            Name: unifiedgosdk.Pointer("online-matrix"),
            Ports: []float64{
                8080.0,
            },
            Status: shared.ComputeTemplateStatusOther.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2025-03-20T07:35:53.763Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeTemplate != nil {
        switch res.ComputeTemplate.Mapped.Type {
            case shared.ComputeTemplateMappedTypeMapOfAny:
                // res.ComputeTemplate.Mapped.MapOfAny is populated
            case shared.ComputeTemplateMappedTypeStr:
                // res.ComputeTemplate.Mapped.Str is populated
            case shared.ComputeTemplateMappedTypeNumber:
                // res.ComputeTemplate.Mapped.Number is populated
            case shared.ComputeTemplateMappedTypeBoolean:
                // res.ComputeTemplate.Mapped.Boolean is populated
            case shared.ComputeTemplateMappedTypeArrayOfComputeTemplate5:
                // res.ComputeTemplate.Mapped.ArrayOfComputeTemplate5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.CreateComputeTemplateRequest](../../pkg/models/operations/createcomputetemplaterequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.CreateComputeTemplateResponse](../../pkg/models/operations/createcomputetemplateresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreateComputeVolume

Creates a ComputeVolume. Provide the unified ComputeVolume fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created ComputeVolume.

### Example Usage

<!-- UsageSnippet language="go" operationID="createComputeVolume" method="post" path="/compute/{connection_id}/volume" example="compute_volume" -->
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

    res, err := s.Compute.CreateComputeVolume(ctx, operations.CreateComputeVolumeRequest{
        ComputeVolume: shared.ComputeVolume{
            CreatedAt: types.MustNewTimeFromString("2022-11-15T15:12:48.055Z"),
            ID: unifiedgosdk.Pointer("92864e2b-43db-4f12-ac75-7b14b53adb53"),
            InstanceIds: []string{},
            Metadata: []shared.ComputeMetadata{},
            Name: unifiedgosdk.Pointer("vol-accommodo"),
            SizeMb: unifiedgosdk.Pointer[float64](1024000.0),
            Status: shared.ComputeVolumeStatusOther.ToPointer(),
            Type: shared.ComputeVolumeTypeHighPerformance.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-03-01T14:57:37.028Z"),
            UsedMb: unifiedgosdk.Pointer[float64](524986.0),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeVolume != nil {
        switch res.ComputeVolume.Mapped.Type {
            case shared.ComputeVolumeMappedTypeMapOfAny:
                // res.ComputeVolume.Mapped.MapOfAny is populated
            case shared.ComputeVolumeMappedTypeStr:
                // res.ComputeVolume.Mapped.Str is populated
            case shared.ComputeVolumeMappedTypeNumber:
                // res.ComputeVolume.Mapped.Number is populated
            case shared.ComputeVolumeMappedTypeBoolean:
                // res.ComputeVolume.Mapped.Boolean is populated
            case shared.ComputeVolumeMappedTypeArrayOfComputeVolume5:
                // res.ComputeVolume.Mapped.ArrayOfComputeVolume5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.CreateComputeVolumeRequest](../../pkg/models/operations/createcomputevolumerequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.CreateComputeVolumeResponse](../../pkg/models/operations/createcomputevolumeresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetComputeDeployment

Retrieves a single ComputeDeployment by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getComputeDeployment" method="get" path="/compute/{connection_id}/deployment/{id}" -->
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

    res, err := s.Compute.GetComputeDeployment(ctx, operations.GetComputeDeploymentRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeDeployment != nil {
        switch res.ComputeDeployment.Mapped.Type {
            case shared.ComputeDeploymentMappedTypeMapOfAny:
                // res.ComputeDeployment.Mapped.MapOfAny is populated
            case shared.ComputeDeploymentMappedTypeStr:
                // res.ComputeDeployment.Mapped.Str is populated
            case shared.ComputeDeploymentMappedTypeNumber:
                // res.ComputeDeployment.Mapped.Number is populated
            case shared.ComputeDeploymentMappedTypeBoolean:
                // res.ComputeDeployment.Mapped.Boolean is populated
            case shared.ComputeDeploymentMappedTypeArrayOfComputeDeployment5:
                // res.ComputeDeployment.Mapped.ArrayOfComputeDeployment5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.GetComputeDeploymentRequest](../../pkg/models/operations/getcomputedeploymentrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.GetComputeDeploymentResponse](../../pkg/models/operations/getcomputedeploymentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetComputeDomain

Retrieves a single ComputeDomain by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getComputeDomain" method="get" path="/compute/{connection_id}/domain/{id}" -->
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

    res, err := s.Compute.GetComputeDomain(ctx, operations.GetComputeDomainRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeDomain != nil {
        switch res.ComputeDomain.Mapped.Type {
            case shared.ComputeDomainMappedTypeMapOfAny:
                // res.ComputeDomain.Mapped.MapOfAny is populated
            case shared.ComputeDomainMappedTypeStr:
                // res.ComputeDomain.Mapped.Str is populated
            case shared.ComputeDomainMappedTypeNumber:
                // res.ComputeDomain.Mapped.Number is populated
            case shared.ComputeDomainMappedTypeBoolean:
                // res.ComputeDomain.Mapped.Boolean is populated
            case shared.ComputeDomainMappedTypeArrayOfComputeDomain5:
                // res.ComputeDomain.Mapped.ArrayOfComputeDomain5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.GetComputeDomainRequest](../../pkg/models/operations/getcomputedomainrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.GetComputeDomainResponse](../../pkg/models/operations/getcomputedomainresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetComputeEnvvar

Retrieves a single ComputeEnvvar by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getComputeEnvvar" method="get" path="/compute/{connection_id}/envvar/{id}" -->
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

    res, err := s.Compute.GetComputeEnvvar(ctx, operations.GetComputeEnvvarRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeEnvvar != nil {
        switch res.ComputeEnvvar.Mapped.Type {
            case shared.ComputeEnvvarMappedTypeMapOfAny:
                // res.ComputeEnvvar.Mapped.MapOfAny is populated
            case shared.ComputeEnvvarMappedTypeStr:
                // res.ComputeEnvvar.Mapped.Str is populated
            case shared.ComputeEnvvarMappedTypeNumber:
                // res.ComputeEnvvar.Mapped.Number is populated
            case shared.ComputeEnvvarMappedTypeBoolean:
                // res.ComputeEnvvar.Mapped.Boolean is populated
            case shared.ComputeEnvvarMappedTypeArrayOfComputeEnvvar5:
                // res.ComputeEnvvar.Mapped.ArrayOfComputeEnvvar5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.GetComputeEnvvarRequest](../../pkg/models/operations/getcomputeenvvarrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.GetComputeEnvvarResponse](../../pkg/models/operations/getcomputeenvvarresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetComputeGputype

Retrieves a single ComputeGputype by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getComputeGputype" method="get" path="/compute/{connection_id}/gputype/{id}" -->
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

    res, err := s.Compute.GetComputeGputype(ctx, operations.GetComputeGputypeRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeGputype != nil {
        switch res.ComputeGputype.Mapped.Type {
            case shared.ComputeGputypeMappedTypeMapOfAny:
                // res.ComputeGputype.Mapped.MapOfAny is populated
            case shared.ComputeGputypeMappedTypeStr:
                // res.ComputeGputype.Mapped.Str is populated
            case shared.ComputeGputypeMappedTypeNumber:
                // res.ComputeGputype.Mapped.Number is populated
            case shared.ComputeGputypeMappedTypeBoolean:
                // res.ComputeGputype.Mapped.Boolean is populated
            case shared.ComputeGputypeMappedTypeArrayOfComputeGputype5:
                // res.ComputeGputype.Mapped.ArrayOfComputeGputype5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.GetComputeGputypeRequest](../../pkg/models/operations/getcomputegputyperequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.GetComputeGputypeResponse](../../pkg/models/operations/getcomputegputyperesponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetComputeInstance

Retrieves a single ComputeInstance by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getComputeInstance" method="get" path="/compute/{connection_id}/instance/{id}" -->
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

    res, err := s.Compute.GetComputeInstance(ctx, operations.GetComputeInstanceRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeInstance != nil {
        switch res.ComputeInstance.Mapped.Type {
            case shared.ComputeInstanceMappedTypeMapOfAny:
                // res.ComputeInstance.Mapped.MapOfAny is populated
            case shared.ComputeInstanceMappedTypeStr:
                // res.ComputeInstance.Mapped.Str is populated
            case shared.ComputeInstanceMappedTypeNumber:
                // res.ComputeInstance.Mapped.Number is populated
            case shared.ComputeInstanceMappedTypeBoolean:
                // res.ComputeInstance.Mapped.Boolean is populated
            case shared.ComputeInstanceMappedTypeArrayOfComputeInstance5:
                // res.ComputeInstance.Mapped.ArrayOfComputeInstance5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.GetComputeInstanceRequest](../../pkg/models/operations/getcomputeinstancerequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.GetComputeInstanceResponse](../../pkg/models/operations/getcomputeinstanceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetComputeKey

Retrieves a single ComputeKey by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getComputeKey" method="get" path="/compute/{connection_id}/key/{id}" -->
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

    res, err := s.Compute.GetComputeKey(ctx, operations.GetComputeKeyRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeKey != nil {
        switch res.ComputeKey.Mapped.Type {
            case shared.ComputeKeyMappedTypeMapOfAny:
                // res.ComputeKey.Mapped.MapOfAny is populated
            case shared.ComputeKeyMappedTypeStr:
                // res.ComputeKey.Mapped.Str is populated
            case shared.ComputeKeyMappedTypeNumber:
                // res.ComputeKey.Mapped.Number is populated
            case shared.ComputeKeyMappedTypeBoolean:
                // res.ComputeKey.Mapped.Boolean is populated
            case shared.ComputeKeyMappedTypeArrayOfComputeKey5:
                // res.ComputeKey.Mapped.ArrayOfComputeKey5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `ctx`                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                  | :heavy_check_mark:                                                                     | The context to use for the request.                                                    |
| `request`                                                                              | [operations.GetComputeKeyRequest](../../pkg/models/operations/getcomputekeyrequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `opts`                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                           | :heavy_minus_sign:                                                                     | The options for this request.                                                          |

### Response

**[*operations.GetComputeKeyResponse](../../pkg/models/operations/getcomputekeyresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetComputeRegion

Retrieves a single ComputeRegion by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getComputeRegion" method="get" path="/compute/{connection_id}/region/{id}" -->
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

    res, err := s.Compute.GetComputeRegion(ctx, operations.GetComputeRegionRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeRegion != nil {
        switch res.ComputeRegion.Mapped.Type {
            case shared.ComputeRegionMappedTypeMapOfAny:
                // res.ComputeRegion.Mapped.MapOfAny is populated
            case shared.ComputeRegionMappedTypeStr:
                // res.ComputeRegion.Mapped.Str is populated
            case shared.ComputeRegionMappedTypeNumber:
                // res.ComputeRegion.Mapped.Number is populated
            case shared.ComputeRegionMappedTypeBoolean:
                // res.ComputeRegion.Mapped.Boolean is populated
            case shared.ComputeRegionMappedTypeArrayOfComputeRegion5:
                // res.ComputeRegion.Mapped.ArrayOfComputeRegion5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.GetComputeRegionRequest](../../pkg/models/operations/getcomputeregionrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.GetComputeRegionResponse](../../pkg/models/operations/getcomputeregionresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetComputeService

Retrieves a single ComputeService by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getComputeService" method="get" path="/compute/{connection_id}/service/{id}" -->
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

    res, err := s.Compute.GetComputeService(ctx, operations.GetComputeServiceRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeService != nil {
        switch res.ComputeService.Mapped.Type {
            case shared.ComputeServiceMappedTypeMapOfAny:
                // res.ComputeService.Mapped.MapOfAny is populated
            case shared.ComputeServiceMappedTypeStr:
                // res.ComputeService.Mapped.Str is populated
            case shared.ComputeServiceMappedTypeNumber:
                // res.ComputeService.Mapped.Number is populated
            case shared.ComputeServiceMappedTypeBoolean:
                // res.ComputeService.Mapped.Boolean is populated
            case shared.ComputeServiceMappedTypeArrayOfComputeService5:
                // res.ComputeService.Mapped.ArrayOfComputeService5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.GetComputeServiceRequest](../../pkg/models/operations/getcomputeservicerequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.GetComputeServiceResponse](../../pkg/models/operations/getcomputeserviceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetComputeSnapshot

Retrieves a single ComputeSnapshot by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getComputeSnapshot" method="get" path="/compute/{connection_id}/snapshot/{id}" -->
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

    res, err := s.Compute.GetComputeSnapshot(ctx, operations.GetComputeSnapshotRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeSnapshot != nil {
        switch res.ComputeSnapshot.Mapped.Type {
            case shared.ComputeSnapshotMappedTypeMapOfAny:
                // res.ComputeSnapshot.Mapped.MapOfAny is populated
            case shared.ComputeSnapshotMappedTypeStr:
                // res.ComputeSnapshot.Mapped.Str is populated
            case shared.ComputeSnapshotMappedTypeNumber:
                // res.ComputeSnapshot.Mapped.Number is populated
            case shared.ComputeSnapshotMappedTypeBoolean:
                // res.ComputeSnapshot.Mapped.Boolean is populated
            case shared.ComputeSnapshotMappedTypeArrayOfComputeSnapshot5:
                // res.ComputeSnapshot.Mapped.ArrayOfComputeSnapshot5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.GetComputeSnapshotRequest](../../pkg/models/operations/getcomputesnapshotrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.GetComputeSnapshotResponse](../../pkg/models/operations/getcomputesnapshotresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetComputeTemplate

Retrieves a single ComputeTemplate by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getComputeTemplate" method="get" path="/compute/{connection_id}/template/{id}" -->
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

    res, err := s.Compute.GetComputeTemplate(ctx, operations.GetComputeTemplateRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeTemplate != nil {
        switch res.ComputeTemplate.Mapped.Type {
            case shared.ComputeTemplateMappedTypeMapOfAny:
                // res.ComputeTemplate.Mapped.MapOfAny is populated
            case shared.ComputeTemplateMappedTypeStr:
                // res.ComputeTemplate.Mapped.Str is populated
            case shared.ComputeTemplateMappedTypeNumber:
                // res.ComputeTemplate.Mapped.Number is populated
            case shared.ComputeTemplateMappedTypeBoolean:
                // res.ComputeTemplate.Mapped.Boolean is populated
            case shared.ComputeTemplateMappedTypeArrayOfComputeTemplate5:
                // res.ComputeTemplate.Mapped.ArrayOfComputeTemplate5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.GetComputeTemplateRequest](../../pkg/models/operations/getcomputetemplaterequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.GetComputeTemplateResponse](../../pkg/models/operations/getcomputetemplateresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetComputeVolume

Retrieves a single ComputeVolume by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getComputeVolume" method="get" path="/compute/{connection_id}/volume/{id}" -->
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

    res, err := s.Compute.GetComputeVolume(ctx, operations.GetComputeVolumeRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeVolume != nil {
        switch res.ComputeVolume.Mapped.Type {
            case shared.ComputeVolumeMappedTypeMapOfAny:
                // res.ComputeVolume.Mapped.MapOfAny is populated
            case shared.ComputeVolumeMappedTypeStr:
                // res.ComputeVolume.Mapped.Str is populated
            case shared.ComputeVolumeMappedTypeNumber:
                // res.ComputeVolume.Mapped.Number is populated
            case shared.ComputeVolumeMappedTypeBoolean:
                // res.ComputeVolume.Mapped.Boolean is populated
            case shared.ComputeVolumeMappedTypeArrayOfComputeVolume5:
                // res.ComputeVolume.Mapped.ArrayOfComputeVolume5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.GetComputeVolumeRequest](../../pkg/models/operations/getcomputevolumerequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.GetComputeVolumeResponse](../../pkg/models/operations/getcomputevolumeresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListComputeDeployments

Returns a list of ComputeDeployments. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listComputeDeployments" method="get" path="/compute/{connection_id}/deployment" -->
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

    res, err := s.Compute.ListComputeDeployments(ctx, operations.ListComputeDeploymentsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeDeployments != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.ListComputeDeploymentsRequest](../../pkg/models/operations/listcomputedeploymentsrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.ListComputeDeploymentsResponse](../../pkg/models/operations/listcomputedeploymentsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListComputeDomains

Returns a list of ComputeDomains. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listComputeDomains" method="get" path="/compute/{connection_id}/domain" -->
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

    res, err := s.Compute.ListComputeDomains(ctx, operations.ListComputeDomainsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeDomains != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.ListComputeDomainsRequest](../../pkg/models/operations/listcomputedomainsrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.ListComputeDomainsResponse](../../pkg/models/operations/listcomputedomainsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListComputeEnvvars

Returns a list of ComputeEnvvars. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listComputeEnvvars" method="get" path="/compute/{connection_id}/envvar" -->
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

    res, err := s.Compute.ListComputeEnvvars(ctx, operations.ListComputeEnvvarsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeEnvvars != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.ListComputeEnvvarsRequest](../../pkg/models/operations/listcomputeenvvarsrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.ListComputeEnvvarsResponse](../../pkg/models/operations/listcomputeenvvarsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListComputeGputypes

Returns a list of ComputeGputypes. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listComputeGputypes" method="get" path="/compute/{connection_id}/gputype" -->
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

    res, err := s.Compute.ListComputeGputypes(ctx, operations.ListComputeGputypesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeGputypes != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.ListComputeGputypesRequest](../../pkg/models/operations/listcomputegputypesrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.ListComputeGputypesResponse](../../pkg/models/operations/listcomputegputypesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListComputeInstances

Returns a list of ComputeInstances. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listComputeInstances" method="get" path="/compute/{connection_id}/instance" -->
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

    res, err := s.Compute.ListComputeInstances(ctx, operations.ListComputeInstancesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeInstances != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.ListComputeInstancesRequest](../../pkg/models/operations/listcomputeinstancesrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.ListComputeInstancesResponse](../../pkg/models/operations/listcomputeinstancesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListComputeKeys

Returns a list of ComputeKeys. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listComputeKeys" method="get" path="/compute/{connection_id}/key" -->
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

    res, err := s.Compute.ListComputeKeys(ctx, operations.ListComputeKeysRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeKeys != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.ListComputeKeysRequest](../../pkg/models/operations/listcomputekeysrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.ListComputeKeysResponse](../../pkg/models/operations/listcomputekeysresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListComputeRegions

Returns a list of ComputeRegions. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listComputeRegions" method="get" path="/compute/{connection_id}/region" -->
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

    res, err := s.Compute.ListComputeRegions(ctx, operations.ListComputeRegionsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeRegions != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.ListComputeRegionsRequest](../../pkg/models/operations/listcomputeregionsrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.ListComputeRegionsResponse](../../pkg/models/operations/listcomputeregionsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListComputeServices

Returns a list of ComputeServices. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listComputeServices" method="get" path="/compute/{connection_id}/service" -->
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

    res, err := s.Compute.ListComputeServices(ctx, operations.ListComputeServicesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeServices != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.ListComputeServicesRequest](../../pkg/models/operations/listcomputeservicesrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.ListComputeServicesResponse](../../pkg/models/operations/listcomputeservicesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListComputeSnapshots

Returns a list of ComputeSnapshots. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listComputeSnapshots" method="get" path="/compute/{connection_id}/snapshot" -->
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

    res, err := s.Compute.ListComputeSnapshots(ctx, operations.ListComputeSnapshotsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeSnapshots != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.ListComputeSnapshotsRequest](../../pkg/models/operations/listcomputesnapshotsrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.ListComputeSnapshotsResponse](../../pkg/models/operations/listcomputesnapshotsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListComputeTemplates

Returns a list of ComputeTemplates. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listComputeTemplates" method="get" path="/compute/{connection_id}/template" -->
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

    res, err := s.Compute.ListComputeTemplates(ctx, operations.ListComputeTemplatesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeTemplates != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.ListComputeTemplatesRequest](../../pkg/models/operations/listcomputetemplatesrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.ListComputeTemplatesResponse](../../pkg/models/operations/listcomputetemplatesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListComputeUsages

Returns a list of ComputeUsages. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listComputeUsages" method="get" path="/compute/{connection_id}/usage" -->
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

    res, err := s.Compute.ListComputeUsages(ctx, operations.ListComputeUsagesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeUsages != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.ListComputeUsagesRequest](../../pkg/models/operations/listcomputeusagesrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.ListComputeUsagesResponse](../../pkg/models/operations/listcomputeusagesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListComputeVolumes

Returns a list of ComputeVolumes. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listComputeVolumes" method="get" path="/compute/{connection_id}/volume" -->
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

    res, err := s.Compute.ListComputeVolumes(ctx, operations.ListComputeVolumesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeVolumes != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.ListComputeVolumesRequest](../../pkg/models/operations/listcomputevolumesrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.ListComputeVolumesResponse](../../pkg/models/operations/listcomputevolumesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchComputeDeployment

Updates the ComputeDeployment identified by `id`. Provide the unified ComputeDeployment fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchComputeDeployment" method="patch" path="/compute/{connection_id}/deployment/{id}" example="compute_deployment" -->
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

    res, err := s.Compute.PatchComputeDeployment(ctx, operations.PatchComputeDeploymentRequest{
        ComputeDeployment: shared.ComputeDeployment{
            Branch: unifiedgosdk.Pointer("develop"),
            CommitIdentifier: unifiedgosdk.Pointer("fe54eefd8fea670bea6d58b4b15d406c4b02b7aa"),
            CommitMessage: unifiedgosdk.Pointer("transmit auxiliary microchip"),
            CreatedAt: types.MustNewTimeFromString("2022-06-07T03:52:04.613Z"),
            Environment: shared.EnvironmentPreview.ToPointer(),
            FinishedAt: types.MustNewTimeFromString("2025-10-17T06:57:59.093Z"),
            ID: unifiedgosdk.Pointer("6ad4c286-40b5-4bf6-bb0c-55f86570eebf"),
            Metadata: []shared.ComputeMetadata{},
            StartedAt: types.MustNewTimeFromString("2025-05-23T03:26:43.975Z"),
            Status: shared.ComputeDeploymentStatusLive.ToPointer(),
            Trigger: shared.TriggerAPI.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-04-25T23:14:41.129Z"),
            URL: unifiedgosdk.Pointer("https://dismal-creature.info"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeDeployment != nil {
        switch res.ComputeDeployment.Mapped.Type {
            case shared.ComputeDeploymentMappedTypeMapOfAny:
                // res.ComputeDeployment.Mapped.MapOfAny is populated
            case shared.ComputeDeploymentMappedTypeStr:
                // res.ComputeDeployment.Mapped.Str is populated
            case shared.ComputeDeploymentMappedTypeNumber:
                // res.ComputeDeployment.Mapped.Number is populated
            case shared.ComputeDeploymentMappedTypeBoolean:
                // res.ComputeDeployment.Mapped.Boolean is populated
            case shared.ComputeDeploymentMappedTypeArrayOfComputeDeployment5:
                // res.ComputeDeployment.Mapped.ArrayOfComputeDeployment5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.PatchComputeDeploymentRequest](../../pkg/models/operations/patchcomputedeploymentrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.PatchComputeDeploymentResponse](../../pkg/models/operations/patchcomputedeploymentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchComputeDomain

Updates the ComputeDomain identified by `id`. Provide the unified ComputeDomain fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchComputeDomain" method="patch" path="/compute/{connection_id}/domain/{id}" example="compute_domain" -->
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

    res, err := s.Compute.PatchComputeDomain(ctx, operations.PatchComputeDomainRequest{
        ComputeDomain: shared.ComputeDomain{
            CreatedAt: types.MustNewTimeFromString("2019-11-22T16:38:26.009Z"),
            ID: unifiedgosdk.Pointer("ef39d7ca-1048-4332-afba-27a5391c882d"),
            IsPrimary: unifiedgosdk.Pointer(false),
            Metadata: []shared.ComputeMetadata{},
            Name: unifiedgosdk.Pointer("steel-hovercraft.humiliating-lender.com"),
            Status: shared.ComputeDomainStatusPending.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2023-12-11T06:22:26.056Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeDomain != nil {
        switch res.ComputeDomain.Mapped.Type {
            case shared.ComputeDomainMappedTypeMapOfAny:
                // res.ComputeDomain.Mapped.MapOfAny is populated
            case shared.ComputeDomainMappedTypeStr:
                // res.ComputeDomain.Mapped.Str is populated
            case shared.ComputeDomainMappedTypeNumber:
                // res.ComputeDomain.Mapped.Number is populated
            case shared.ComputeDomainMappedTypeBoolean:
                // res.ComputeDomain.Mapped.Boolean is populated
            case shared.ComputeDomainMappedTypeArrayOfComputeDomain5:
                // res.ComputeDomain.Mapped.ArrayOfComputeDomain5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.PatchComputeDomainRequest](../../pkg/models/operations/patchcomputedomainrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.PatchComputeDomainResponse](../../pkg/models/operations/patchcomputedomainresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchComputeEnvvar

Updates the ComputeEnvvar identified by `id`. Provide the unified ComputeEnvvar fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchComputeEnvvar" method="patch" path="/compute/{connection_id}/envvar/{id}" example="compute_envvar" -->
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

    res, err := s.Compute.PatchComputeEnvvar(ctx, operations.PatchComputeEnvvarRequest{
        ComputeEnvvar: shared.ComputeEnvvar{
            CreatedAt: types.MustNewTimeFromString("2021-08-16T07:52:27.306Z"),
            Environments: []shared.PropertyComputeEnvvarEnvironments{
                shared.PropertyComputeEnvvarEnvironmentsPreview,
            },
            ID: unifiedgosdk.Pointer("9d158855-0dd8-4fb9-ac6e-405361a3df9b"),
            IsSecret: unifiedgosdk.Pointer(true),
            Metadata: []shared.ComputeMetadata{},
            Name: unifiedgosdk.Pointer("CLAMO_TOLLO"),
            UpdatedAt: types.MustNewTimeFromString("2025-08-21T22:58:42.893Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeEnvvar != nil {
        switch res.ComputeEnvvar.Mapped.Type {
            case shared.ComputeEnvvarMappedTypeMapOfAny:
                // res.ComputeEnvvar.Mapped.MapOfAny is populated
            case shared.ComputeEnvvarMappedTypeStr:
                // res.ComputeEnvvar.Mapped.Str is populated
            case shared.ComputeEnvvarMappedTypeNumber:
                // res.ComputeEnvvar.Mapped.Number is populated
            case shared.ComputeEnvvarMappedTypeBoolean:
                // res.ComputeEnvvar.Mapped.Boolean is populated
            case shared.ComputeEnvvarMappedTypeArrayOfComputeEnvvar5:
                // res.ComputeEnvvar.Mapped.ArrayOfComputeEnvvar5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.PatchComputeEnvvarRequest](../../pkg/models/operations/patchcomputeenvvarrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.PatchComputeEnvvarResponse](../../pkg/models/operations/patchcomputeenvvarresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchComputeInstance

Updates the ComputeInstance identified by `id`. Provide the unified ComputeInstance fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchComputeInstance" method="patch" path="/compute/{connection_id}/instance/{id}" example="compute_instance" -->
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

    res, err := s.Compute.PatchComputeInstance(ctx, operations.PatchComputeInstanceRequest{
        ComputeInstance: shared.ComputeInstance{
            AllowedActions: []shared.PropertyComputeInstanceAllowedActions{
                shared.PropertyComputeInstanceAllowedActionsTerminate,
            },
            Architecture: shared.ComputeInstanceArchitectureOther.ToPointer(),
            CPUCount: unifiedgosdk.Pointer[float64](8.0),
            CreatedAt: types.MustNewTimeFromString("2022-10-07T14:18:53.874Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            DiskMb: unifiedgosdk.Pointer[float64](1024000.0),
            Endpoints: []shared.ComputeEndpoint{
                shared.ComputeEndpoint{
                    IsAuthRequired: unifiedgosdk.Pointer(true),
                    Port: unifiedgosdk.Pointer[float64](8080.0),
                    Protocol: shared.ProtocolHTTPS.ToPointer(),
                    URL: unifiedgosdk.Pointer("https://equatorial-fog.net/"),
                },
            },
            GpuCount: unifiedgosdk.Pointer[float64](0.0),
            HasInternetAccess: unifiedgosdk.Pointer(true),
            ID: unifiedgosdk.Pointer("d64e3426-8fe4-4936-a782-3ddc578caf6a"),
            Image: unifiedgosdk.Pointer("ubuntu:24.04"),
            Market: shared.MarketSpot.ToPointer(),
            MemoryMb: unifiedgosdk.Pointer[float64](2048.0),
            Metadata: []shared.ComputeMetadata{},
            Name: unifiedgosdk.Pointer("optical-microchip"),
            OnIdle: shared.OnIdleTerminate.ToPointer(),
            PriceAmount: unifiedgosdk.Pointer[float64](24.90336107776966),
            PriceUnit: shared.PriceUnitPerInstanceHour.ToPointer(),
            ProjectIdentifier: unifiedgosdk.Pointer("7sg547Kriv"),
            SSH: &shared.PropertyComputeInstanceSSH{
                Host: unifiedgosdk.Pointer("206.84.216.197"),
                Port: unifiedgosdk.Pointer[float64](22.0),
                Username: unifiedgosdk.Pointer("root"),
            },
            StartedAt: types.MustNewTimeFromString("2025-05-03T02:42:40.816Z"),
            Status: shared.ComputeInstanceStatusError.ToPointer(),
            StatusReason: unifiedgosdk.Pointer("Alioqui reiciendis arca."),
            Type: shared.ComputeInstanceTypeBaremetal.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2025-07-30T02:34:56.942Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeInstance != nil {
        switch res.ComputeInstance.Mapped.Type {
            case shared.ComputeInstanceMappedTypeMapOfAny:
                // res.ComputeInstance.Mapped.MapOfAny is populated
            case shared.ComputeInstanceMappedTypeStr:
                // res.ComputeInstance.Mapped.Str is populated
            case shared.ComputeInstanceMappedTypeNumber:
                // res.ComputeInstance.Mapped.Number is populated
            case shared.ComputeInstanceMappedTypeBoolean:
                // res.ComputeInstance.Mapped.Boolean is populated
            case shared.ComputeInstanceMappedTypeArrayOfComputeInstance5:
                // res.ComputeInstance.Mapped.ArrayOfComputeInstance5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.PatchComputeInstanceRequest](../../pkg/models/operations/patchcomputeinstancerequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.PatchComputeInstanceResponse](../../pkg/models/operations/patchcomputeinstanceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchComputeKey

Updates the ComputeKey identified by `id`. Provide the unified ComputeKey fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchComputeKey" method="patch" path="/compute/{connection_id}/key/{id}" example="compute_key" -->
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

    res, err := s.Compute.PatchComputeKey(ctx, operations.PatchComputeKeyRequest{
        ComputeKey: shared.ComputeKey{
            CreatedAt: types.MustNewTimeFromString("2023-08-19T14:31:46.492Z"),
            ID: unifiedgosdk.Pointer("55696cfd-18b4-43cd-b652-64aa25c2ae8f"),
            Metadata: []shared.ComputeMetadata{},
            Name: unifiedgosdk.Pointer("huels-secret"),
            Type: shared.ComputeKeyTypeSecret.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-10-30T12:55:57.291Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeKey != nil {
        switch res.ComputeKey.Mapped.Type {
            case shared.ComputeKeyMappedTypeMapOfAny:
                // res.ComputeKey.Mapped.MapOfAny is populated
            case shared.ComputeKeyMappedTypeStr:
                // res.ComputeKey.Mapped.Str is populated
            case shared.ComputeKeyMappedTypeNumber:
                // res.ComputeKey.Mapped.Number is populated
            case shared.ComputeKeyMappedTypeBoolean:
                // res.ComputeKey.Mapped.Boolean is populated
            case shared.ComputeKeyMappedTypeArrayOfComputeKey5:
                // res.ComputeKey.Mapped.ArrayOfComputeKey5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.PatchComputeKeyRequest](../../pkg/models/operations/patchcomputekeyrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.PatchComputeKeyResponse](../../pkg/models/operations/patchcomputekeyresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchComputeService

Updates the ComputeService identified by `id`. Provide the unified ComputeService fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchComputeService" method="patch" path="/compute/{connection_id}/service/{id}" example="compute_service" -->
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

    res, err := s.Compute.PatchComputeService(ctx, operations.PatchComputeServiceRequest{
        ComputeService: shared.ComputeService{
            Branch: unifiedgosdk.Pointer("main"),
            BuildCommand: unifiedgosdk.Pointer("npm run build"),
            CreatedAt: types.MustNewTimeFromString("2023-10-04T02:06:29.391Z"),
            ID: unifiedgosdk.Pointer("2751c8a0-4674-4a3b-87b7-b7e6d698bbdc"),
            InstanceCount: unifiedgosdk.Pointer[float64](6.0),
            MaxInstanceCount: unifiedgosdk.Pointer[float64](6.0),
            Metadata: []shared.ComputeMetadata{},
            MinInstanceCount: unifiedgosdk.Pointer[float64](1.0),
            Name: unifiedgosdk.Pointer("infatuated-operating"),
            ProjectIdentifier: unifiedgosdk.Pointer("vPfiw4BdJh"),
            RepoURL: unifiedgosdk.Pointer("https://github.com/Alexie.Bartoletti/infatuated-operating"),
            Runtime: unifiedgosdk.Pointer("python"),
            Status: shared.ComputeServiceStatusSuspended.ToPointer(),
            Type: shared.ComputeServiceTypeOther.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2025-05-07T03:55:00.096Z"),
            URL: unifiedgosdk.Pointer("https://infatuated-operating.warlike-publication.name"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeService != nil {
        switch res.ComputeService.Mapped.Type {
            case shared.ComputeServiceMappedTypeMapOfAny:
                // res.ComputeService.Mapped.MapOfAny is populated
            case shared.ComputeServiceMappedTypeStr:
                // res.ComputeService.Mapped.Str is populated
            case shared.ComputeServiceMappedTypeNumber:
                // res.ComputeService.Mapped.Number is populated
            case shared.ComputeServiceMappedTypeBoolean:
                // res.ComputeService.Mapped.Boolean is populated
            case shared.ComputeServiceMappedTypeArrayOfComputeService5:
                // res.ComputeService.Mapped.ArrayOfComputeService5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.PatchComputeServiceRequest](../../pkg/models/operations/patchcomputeservicerequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.PatchComputeServiceResponse](../../pkg/models/operations/patchcomputeserviceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchComputeSnapshot

Updates the ComputeSnapshot identified by `id`. Provide the unified ComputeSnapshot fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchComputeSnapshot" method="patch" path="/compute/{connection_id}/snapshot/{id}" example="compute_snapshot" -->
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

    res, err := s.Compute.PatchComputeSnapshot(ctx, operations.PatchComputeSnapshotRequest{
        ComputeSnapshot: shared.ComputeSnapshot{
            CreatedAt: types.MustNewTimeFromString("2021-09-24T14:40:06.110Z"),
            ID: unifiedgosdk.Pointer("ff9b2cbc-fafc-4cc6-9141-c55e8d783050"),
            Metadata: []shared.ComputeMetadata{},
            Name: unifiedgosdk.Pointer("snap-cito"),
            SizeMb: unifiedgosdk.Pointer[float64](169984.0),
            Status: shared.ComputeSnapshotStatusDeleting.ToPointer(),
            Type: shared.ComputeSnapshotTypeDisk.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-05-28T12:19:16.257Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeSnapshot != nil {
        switch res.ComputeSnapshot.Mapped.Type {
            case shared.ComputeSnapshotMappedTypeMapOfAny:
                // res.ComputeSnapshot.Mapped.MapOfAny is populated
            case shared.ComputeSnapshotMappedTypeStr:
                // res.ComputeSnapshot.Mapped.Str is populated
            case shared.ComputeSnapshotMappedTypeNumber:
                // res.ComputeSnapshot.Mapped.Number is populated
            case shared.ComputeSnapshotMappedTypeBoolean:
                // res.ComputeSnapshot.Mapped.Boolean is populated
            case shared.ComputeSnapshotMappedTypeArrayOfComputeSnapshot5:
                // res.ComputeSnapshot.Mapped.ArrayOfComputeSnapshot5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.PatchComputeSnapshotRequest](../../pkg/models/operations/patchcomputesnapshotrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.PatchComputeSnapshotResponse](../../pkg/models/operations/patchcomputesnapshotresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchComputeTemplate

Updates the ComputeTemplate identified by `id`. Provide the unified ComputeTemplate fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchComputeTemplate" method="patch" path="/compute/{connection_id}/template/{id}" example="compute_template" -->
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

    res, err := s.Compute.PatchComputeTemplate(ctx, operations.PatchComputeTemplateRequest{
        ComputeTemplate: shared.ComputeTemplate{
            CPUCount: unifiedgosdk.Pointer[float64](4.0),
            CreatedAt: types.MustNewTimeFromString("2023-02-23T03:28:59.864Z"),
            DiskMb: unifiedgosdk.Pointer[float64](10240.0),
            Dockerfile: unifiedgosdk.Pointer("FROM ubuntu:24.04\nRUN apt-get update"),
            GpuCount: unifiedgosdk.Pointer[float64](2.0),
            GpuModel: shared.ComputeTemplateGpuModelNvidiaGh200.ToPointer(),
            ID: unifiedgosdk.Pointer("fe2df1ea-7c99-494d-b31b-657e9166f4f3"),
            Image: unifiedgosdk.Pointer("jaunty-tarragon/demum:5.2"),
            IsPublic: unifiedgosdk.Pointer(false),
            LastUsedAt: types.MustNewTimeFromString("2026-05-18T07:40:28.865Z"),
            MemoryMb: unifiedgosdk.Pointer[float64](8192.0),
            Metadata: []shared.ComputeMetadata{},
            Name: unifiedgosdk.Pointer("online-matrix"),
            Ports: []float64{
                8080.0,
            },
            Status: shared.ComputeTemplateStatusOther.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2025-03-20T07:35:53.768Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeTemplate != nil {
        switch res.ComputeTemplate.Mapped.Type {
            case shared.ComputeTemplateMappedTypeMapOfAny:
                // res.ComputeTemplate.Mapped.MapOfAny is populated
            case shared.ComputeTemplateMappedTypeStr:
                // res.ComputeTemplate.Mapped.Str is populated
            case shared.ComputeTemplateMappedTypeNumber:
                // res.ComputeTemplate.Mapped.Number is populated
            case shared.ComputeTemplateMappedTypeBoolean:
                // res.ComputeTemplate.Mapped.Boolean is populated
            case shared.ComputeTemplateMappedTypeArrayOfComputeTemplate5:
                // res.ComputeTemplate.Mapped.ArrayOfComputeTemplate5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.PatchComputeTemplateRequest](../../pkg/models/operations/patchcomputetemplaterequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.PatchComputeTemplateResponse](../../pkg/models/operations/patchcomputetemplateresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchComputeVolume

Updates the ComputeVolume identified by `id`. Provide the unified ComputeVolume fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchComputeVolume" method="patch" path="/compute/{connection_id}/volume/{id}" example="compute_volume" -->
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

    res, err := s.Compute.PatchComputeVolume(ctx, operations.PatchComputeVolumeRequest{
        ComputeVolume: shared.ComputeVolume{
            CreatedAt: types.MustNewTimeFromString("2022-11-15T15:12:48.055Z"),
            ID: unifiedgosdk.Pointer("0265657b-a294-48ac-b0d3-c8b149ec401f"),
            InstanceIds: []string{},
            Metadata: []shared.ComputeMetadata{},
            Name: unifiedgosdk.Pointer("vol-accommodo"),
            SizeMb: unifiedgosdk.Pointer[float64](1024000.0),
            Status: shared.ComputeVolumeStatusOther.ToPointer(),
            Type: shared.ComputeVolumeTypeHighPerformance.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-03-01T14:57:37.029Z"),
            UsedMb: unifiedgosdk.Pointer[float64](524986.0),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeVolume != nil {
        switch res.ComputeVolume.Mapped.Type {
            case shared.ComputeVolumeMappedTypeMapOfAny:
                // res.ComputeVolume.Mapped.MapOfAny is populated
            case shared.ComputeVolumeMappedTypeStr:
                // res.ComputeVolume.Mapped.Str is populated
            case shared.ComputeVolumeMappedTypeNumber:
                // res.ComputeVolume.Mapped.Number is populated
            case shared.ComputeVolumeMappedTypeBoolean:
                // res.ComputeVolume.Mapped.Boolean is populated
            case shared.ComputeVolumeMappedTypeArrayOfComputeVolume5:
                // res.ComputeVolume.Mapped.ArrayOfComputeVolume5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.PatchComputeVolumeRequest](../../pkg/models/operations/patchcomputevolumerequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.PatchComputeVolumeResponse](../../pkg/models/operations/patchcomputevolumeresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveComputeDeployment

Deletes the ComputeDeployment identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeComputeDeployment" method="delete" path="/compute/{connection_id}/deployment/{id}" -->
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

    res, err := s.Compute.RemoveComputeDeployment(ctx, operations.RemoveComputeDeploymentRequest{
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
| `request`                                                                                                  | [operations.RemoveComputeDeploymentRequest](../../pkg/models/operations/removecomputedeploymentrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.RemoveComputeDeploymentResponse](../../pkg/models/operations/removecomputedeploymentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveComputeDomain

Deletes the ComputeDomain identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeComputeDomain" method="delete" path="/compute/{connection_id}/domain/{id}" -->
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

    res, err := s.Compute.RemoveComputeDomain(ctx, operations.RemoveComputeDomainRequest{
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
| `request`                                                                                          | [operations.RemoveComputeDomainRequest](../../pkg/models/operations/removecomputedomainrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.RemoveComputeDomainResponse](../../pkg/models/operations/removecomputedomainresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveComputeEnvvar

Deletes the ComputeEnvvar identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeComputeEnvvar" method="delete" path="/compute/{connection_id}/envvar/{id}" -->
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

    res, err := s.Compute.RemoveComputeEnvvar(ctx, operations.RemoveComputeEnvvarRequest{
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
| `request`                                                                                          | [operations.RemoveComputeEnvvarRequest](../../pkg/models/operations/removecomputeenvvarrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.RemoveComputeEnvvarResponse](../../pkg/models/operations/removecomputeenvvarresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveComputeInstance

Deletes the ComputeInstance identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeComputeInstance" method="delete" path="/compute/{connection_id}/instance/{id}" -->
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

    res, err := s.Compute.RemoveComputeInstance(ctx, operations.RemoveComputeInstanceRequest{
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

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.RemoveComputeInstanceRequest](../../pkg/models/operations/removecomputeinstancerequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.RemoveComputeInstanceResponse](../../pkg/models/operations/removecomputeinstanceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveComputeKey

Deletes the ComputeKey identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeComputeKey" method="delete" path="/compute/{connection_id}/key/{id}" -->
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

    res, err := s.Compute.RemoveComputeKey(ctx, operations.RemoveComputeKeyRequest{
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
| `request`                                                                                    | [operations.RemoveComputeKeyRequest](../../pkg/models/operations/removecomputekeyrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.RemoveComputeKeyResponse](../../pkg/models/operations/removecomputekeyresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveComputeService

Deletes the ComputeService identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeComputeService" method="delete" path="/compute/{connection_id}/service/{id}" -->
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

    res, err := s.Compute.RemoveComputeService(ctx, operations.RemoveComputeServiceRequest{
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
| `request`                                                                                            | [operations.RemoveComputeServiceRequest](../../pkg/models/operations/removecomputeservicerequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.RemoveComputeServiceResponse](../../pkg/models/operations/removecomputeserviceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveComputeSnapshot

Deletes the ComputeSnapshot identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeComputeSnapshot" method="delete" path="/compute/{connection_id}/snapshot/{id}" -->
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

    res, err := s.Compute.RemoveComputeSnapshot(ctx, operations.RemoveComputeSnapshotRequest{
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

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.RemoveComputeSnapshotRequest](../../pkg/models/operations/removecomputesnapshotrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.RemoveComputeSnapshotResponse](../../pkg/models/operations/removecomputesnapshotresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveComputeTemplate

Deletes the ComputeTemplate identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeComputeTemplate" method="delete" path="/compute/{connection_id}/template/{id}" -->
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

    res, err := s.Compute.RemoveComputeTemplate(ctx, operations.RemoveComputeTemplateRequest{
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

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.RemoveComputeTemplateRequest](../../pkg/models/operations/removecomputetemplaterequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.RemoveComputeTemplateResponse](../../pkg/models/operations/removecomputetemplateresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveComputeVolume

Deletes the ComputeVolume identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeComputeVolume" method="delete" path="/compute/{connection_id}/volume/{id}" -->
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

    res, err := s.Compute.RemoveComputeVolume(ctx, operations.RemoveComputeVolumeRequest{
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
| `request`                                                                                          | [operations.RemoveComputeVolumeRequest](../../pkg/models/operations/removecomputevolumerequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.RemoveComputeVolumeResponse](../../pkg/models/operations/removecomputevolumeresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateComputeDeployment

Updates the ComputeDeployment identified by `id`. Provide the unified ComputeDeployment fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateComputeDeployment" method="put" path="/compute/{connection_id}/deployment/{id}" example="compute_deployment" -->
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

    res, err := s.Compute.UpdateComputeDeployment(ctx, operations.UpdateComputeDeploymentRequest{
        ComputeDeployment: shared.ComputeDeployment{
            Branch: unifiedgosdk.Pointer("develop"),
            CommitIdentifier: unifiedgosdk.Pointer("fe54eefd8fea670bea6d58b4b15d406c4b02b7aa"),
            CommitMessage: unifiedgosdk.Pointer("transmit auxiliary microchip"),
            CreatedAt: types.MustNewTimeFromString("2022-06-07T03:52:04.613Z"),
            Environment: shared.EnvironmentPreview.ToPointer(),
            FinishedAt: types.MustNewTimeFromString("2025-10-17T06:57:59.093Z"),
            ID: unifiedgosdk.Pointer("6ad4c286-40b5-4bf6-bb0c-55f86570eebf"),
            Metadata: []shared.ComputeMetadata{},
            StartedAt: types.MustNewTimeFromString("2025-05-23T03:26:43.975Z"),
            Status: shared.ComputeDeploymentStatusLive.ToPointer(),
            Trigger: shared.TriggerAPI.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-04-25T23:14:41.129Z"),
            URL: unifiedgosdk.Pointer("https://dismal-creature.info"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeDeployment != nil {
        switch res.ComputeDeployment.Mapped.Type {
            case shared.ComputeDeploymentMappedTypeMapOfAny:
                // res.ComputeDeployment.Mapped.MapOfAny is populated
            case shared.ComputeDeploymentMappedTypeStr:
                // res.ComputeDeployment.Mapped.Str is populated
            case shared.ComputeDeploymentMappedTypeNumber:
                // res.ComputeDeployment.Mapped.Number is populated
            case shared.ComputeDeploymentMappedTypeBoolean:
                // res.ComputeDeployment.Mapped.Boolean is populated
            case shared.ComputeDeploymentMappedTypeArrayOfComputeDeployment5:
                // res.ComputeDeployment.Mapped.ArrayOfComputeDeployment5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                      | :heavy_check_mark:                                                                                         | The context to use for the request.                                                                        |
| `request`                                                                                                  | [operations.UpdateComputeDeploymentRequest](../../pkg/models/operations/updatecomputedeploymentrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.UpdateComputeDeploymentResponse](../../pkg/models/operations/updatecomputedeploymentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateComputeDomain

Updates the ComputeDomain identified by `id`. Provide the unified ComputeDomain fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateComputeDomain" method="put" path="/compute/{connection_id}/domain/{id}" example="compute_domain" -->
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

    res, err := s.Compute.UpdateComputeDomain(ctx, operations.UpdateComputeDomainRequest{
        ComputeDomain: shared.ComputeDomain{
            CreatedAt: types.MustNewTimeFromString("2019-11-22T16:38:26.009Z"),
            ID: unifiedgosdk.Pointer("ef39d7ca-1048-4332-afba-27a5391c882d"),
            IsPrimary: unifiedgosdk.Pointer(false),
            Metadata: []shared.ComputeMetadata{},
            Name: unifiedgosdk.Pointer("steel-hovercraft.humiliating-lender.com"),
            Status: shared.ComputeDomainStatusPending.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2023-12-11T06:22:26.056Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeDomain != nil {
        switch res.ComputeDomain.Mapped.Type {
            case shared.ComputeDomainMappedTypeMapOfAny:
                // res.ComputeDomain.Mapped.MapOfAny is populated
            case shared.ComputeDomainMappedTypeStr:
                // res.ComputeDomain.Mapped.Str is populated
            case shared.ComputeDomainMappedTypeNumber:
                // res.ComputeDomain.Mapped.Number is populated
            case shared.ComputeDomainMappedTypeBoolean:
                // res.ComputeDomain.Mapped.Boolean is populated
            case shared.ComputeDomainMappedTypeArrayOfComputeDomain5:
                // res.ComputeDomain.Mapped.ArrayOfComputeDomain5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.UpdateComputeDomainRequest](../../pkg/models/operations/updatecomputedomainrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.UpdateComputeDomainResponse](../../pkg/models/operations/updatecomputedomainresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateComputeEnvvar

Updates the ComputeEnvvar identified by `id`. Provide the unified ComputeEnvvar fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateComputeEnvvar" method="put" path="/compute/{connection_id}/envvar/{id}" example="compute_envvar" -->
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

    res, err := s.Compute.UpdateComputeEnvvar(ctx, operations.UpdateComputeEnvvarRequest{
        ComputeEnvvar: shared.ComputeEnvvar{
            CreatedAt: types.MustNewTimeFromString("2021-08-16T07:52:27.306Z"),
            Environments: []shared.PropertyComputeEnvvarEnvironments{
                shared.PropertyComputeEnvvarEnvironmentsPreview,
            },
            ID: unifiedgosdk.Pointer("9d158855-0dd8-4fb9-ac6e-405361a3df9b"),
            IsSecret: unifiedgosdk.Pointer(true),
            Metadata: []shared.ComputeMetadata{},
            Name: unifiedgosdk.Pointer("CLAMO_TOLLO"),
            UpdatedAt: types.MustNewTimeFromString("2025-08-21T22:58:42.893Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeEnvvar != nil {
        switch res.ComputeEnvvar.Mapped.Type {
            case shared.ComputeEnvvarMappedTypeMapOfAny:
                // res.ComputeEnvvar.Mapped.MapOfAny is populated
            case shared.ComputeEnvvarMappedTypeStr:
                // res.ComputeEnvvar.Mapped.Str is populated
            case shared.ComputeEnvvarMappedTypeNumber:
                // res.ComputeEnvvar.Mapped.Number is populated
            case shared.ComputeEnvvarMappedTypeBoolean:
                // res.ComputeEnvvar.Mapped.Boolean is populated
            case shared.ComputeEnvvarMappedTypeArrayOfComputeEnvvar5:
                // res.ComputeEnvvar.Mapped.ArrayOfComputeEnvvar5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.UpdateComputeEnvvarRequest](../../pkg/models/operations/updatecomputeenvvarrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.UpdateComputeEnvvarResponse](../../pkg/models/operations/updatecomputeenvvarresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateComputeInstance

Updates the ComputeInstance identified by `id`. Provide the unified ComputeInstance fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateComputeInstance" method="put" path="/compute/{connection_id}/instance/{id}" example="compute_instance" -->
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

    res, err := s.Compute.UpdateComputeInstance(ctx, operations.UpdateComputeInstanceRequest{
        ComputeInstance: shared.ComputeInstance{
            AllowedActions: []shared.PropertyComputeInstanceAllowedActions{
                shared.PropertyComputeInstanceAllowedActionsTerminate,
            },
            Architecture: shared.ComputeInstanceArchitectureOther.ToPointer(),
            CPUCount: unifiedgosdk.Pointer[float64](8.0),
            CreatedAt: types.MustNewTimeFromString("2022-10-07T14:18:53.874Z"),
            Currency: unifiedgosdk.Pointer("USD"),
            DiskMb: unifiedgosdk.Pointer[float64](1024000.0),
            Endpoints: []shared.ComputeEndpoint{
                shared.ComputeEndpoint{
                    IsAuthRequired: unifiedgosdk.Pointer(true),
                    Port: unifiedgosdk.Pointer[float64](8080.0),
                    Protocol: shared.ProtocolHTTPS.ToPointer(),
                    URL: unifiedgosdk.Pointer("https://equatorial-fog.net/"),
                },
            },
            GpuCount: unifiedgosdk.Pointer[float64](0.0),
            HasInternetAccess: unifiedgosdk.Pointer(true),
            ID: unifiedgosdk.Pointer("d64e3426-8fe4-4936-a782-3ddc578caf6a"),
            Image: unifiedgosdk.Pointer("ubuntu:24.04"),
            Market: shared.MarketSpot.ToPointer(),
            MemoryMb: unifiedgosdk.Pointer[float64](2048.0),
            Metadata: []shared.ComputeMetadata{},
            Name: unifiedgosdk.Pointer("optical-microchip"),
            OnIdle: shared.OnIdleTerminate.ToPointer(),
            PriceAmount: unifiedgosdk.Pointer[float64](24.90336107776966),
            PriceUnit: shared.PriceUnitPerInstanceHour.ToPointer(),
            ProjectIdentifier: unifiedgosdk.Pointer("7sg547Kriv"),
            SSH: &shared.PropertyComputeInstanceSSH{
                Host: unifiedgosdk.Pointer("206.84.216.197"),
                Port: unifiedgosdk.Pointer[float64](22.0),
                Username: unifiedgosdk.Pointer("root"),
            },
            StartedAt: types.MustNewTimeFromString("2025-05-03T02:42:40.816Z"),
            Status: shared.ComputeInstanceStatusError.ToPointer(),
            StatusReason: unifiedgosdk.Pointer("Alioqui reiciendis arca."),
            Type: shared.ComputeInstanceTypeBaremetal.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2025-07-30T02:34:56.942Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeInstance != nil {
        switch res.ComputeInstance.Mapped.Type {
            case shared.ComputeInstanceMappedTypeMapOfAny:
                // res.ComputeInstance.Mapped.MapOfAny is populated
            case shared.ComputeInstanceMappedTypeStr:
                // res.ComputeInstance.Mapped.Str is populated
            case shared.ComputeInstanceMappedTypeNumber:
                // res.ComputeInstance.Mapped.Number is populated
            case shared.ComputeInstanceMappedTypeBoolean:
                // res.ComputeInstance.Mapped.Boolean is populated
            case shared.ComputeInstanceMappedTypeArrayOfComputeInstance5:
                // res.ComputeInstance.Mapped.ArrayOfComputeInstance5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.UpdateComputeInstanceRequest](../../pkg/models/operations/updatecomputeinstancerequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.UpdateComputeInstanceResponse](../../pkg/models/operations/updatecomputeinstanceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateComputeKey

Updates the ComputeKey identified by `id`. Provide the unified ComputeKey fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateComputeKey" method="put" path="/compute/{connection_id}/key/{id}" example="compute_key" -->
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

    res, err := s.Compute.UpdateComputeKey(ctx, operations.UpdateComputeKeyRequest{
        ComputeKey: shared.ComputeKey{
            CreatedAt: types.MustNewTimeFromString("2023-08-19T14:31:46.492Z"),
            ID: unifiedgosdk.Pointer("55696cfd-18b4-43cd-b652-64aa25c2ae8f"),
            Metadata: []shared.ComputeMetadata{},
            Name: unifiedgosdk.Pointer("huels-secret"),
            Type: shared.ComputeKeyTypeSecret.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-10-30T12:55:57.291Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeKey != nil {
        switch res.ComputeKey.Mapped.Type {
            case shared.ComputeKeyMappedTypeMapOfAny:
                // res.ComputeKey.Mapped.MapOfAny is populated
            case shared.ComputeKeyMappedTypeStr:
                // res.ComputeKey.Mapped.Str is populated
            case shared.ComputeKeyMappedTypeNumber:
                // res.ComputeKey.Mapped.Number is populated
            case shared.ComputeKeyMappedTypeBoolean:
                // res.ComputeKey.Mapped.Boolean is populated
            case shared.ComputeKeyMappedTypeArrayOfComputeKey5:
                // res.ComputeKey.Mapped.ArrayOfComputeKey5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.UpdateComputeKeyRequest](../../pkg/models/operations/updatecomputekeyrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.UpdateComputeKeyResponse](../../pkg/models/operations/updatecomputekeyresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateComputeService

Updates the ComputeService identified by `id`. Provide the unified ComputeService fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateComputeService" method="put" path="/compute/{connection_id}/service/{id}" example="compute_service" -->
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

    res, err := s.Compute.UpdateComputeService(ctx, operations.UpdateComputeServiceRequest{
        ComputeService: shared.ComputeService{
            Branch: unifiedgosdk.Pointer("main"),
            BuildCommand: unifiedgosdk.Pointer("npm run build"),
            CreatedAt: types.MustNewTimeFromString("2023-10-04T02:06:29.391Z"),
            ID: unifiedgosdk.Pointer("2751c8a0-4674-4a3b-87b7-b7e6d698bbdc"),
            InstanceCount: unifiedgosdk.Pointer[float64](6.0),
            MaxInstanceCount: unifiedgosdk.Pointer[float64](6.0),
            Metadata: []shared.ComputeMetadata{},
            MinInstanceCount: unifiedgosdk.Pointer[float64](1.0),
            Name: unifiedgosdk.Pointer("infatuated-operating"),
            ProjectIdentifier: unifiedgosdk.Pointer("vPfiw4BdJh"),
            RepoURL: unifiedgosdk.Pointer("https://github.com/Alexie.Bartoletti/infatuated-operating"),
            Runtime: unifiedgosdk.Pointer("python"),
            Status: shared.ComputeServiceStatusSuspended.ToPointer(),
            Type: shared.ComputeServiceTypeOther.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2025-05-07T03:55:00.096Z"),
            URL: unifiedgosdk.Pointer("https://infatuated-operating.warlike-publication.name"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeService != nil {
        switch res.ComputeService.Mapped.Type {
            case shared.ComputeServiceMappedTypeMapOfAny:
                // res.ComputeService.Mapped.MapOfAny is populated
            case shared.ComputeServiceMappedTypeStr:
                // res.ComputeService.Mapped.Str is populated
            case shared.ComputeServiceMappedTypeNumber:
                // res.ComputeService.Mapped.Number is populated
            case shared.ComputeServiceMappedTypeBoolean:
                // res.ComputeService.Mapped.Boolean is populated
            case shared.ComputeServiceMappedTypeArrayOfComputeService5:
                // res.ComputeService.Mapped.ArrayOfComputeService5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.UpdateComputeServiceRequest](../../pkg/models/operations/updatecomputeservicerequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.UpdateComputeServiceResponse](../../pkg/models/operations/updatecomputeserviceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateComputeSnapshot

Updates the ComputeSnapshot identified by `id`. Provide the unified ComputeSnapshot fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateComputeSnapshot" method="put" path="/compute/{connection_id}/snapshot/{id}" example="compute_snapshot" -->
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

    res, err := s.Compute.UpdateComputeSnapshot(ctx, operations.UpdateComputeSnapshotRequest{
        ComputeSnapshot: shared.ComputeSnapshot{
            CreatedAt: types.MustNewTimeFromString("2021-09-24T14:40:06.110Z"),
            ID: unifiedgosdk.Pointer("ff9b2cbc-fafc-4cc6-9141-c55e8d783050"),
            Metadata: []shared.ComputeMetadata{},
            Name: unifiedgosdk.Pointer("snap-cito"),
            SizeMb: unifiedgosdk.Pointer[float64](169984.0),
            Status: shared.ComputeSnapshotStatusDeleting.ToPointer(),
            Type: shared.ComputeSnapshotTypeDisk.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-05-28T12:19:16.257Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeSnapshot != nil {
        switch res.ComputeSnapshot.Mapped.Type {
            case shared.ComputeSnapshotMappedTypeMapOfAny:
                // res.ComputeSnapshot.Mapped.MapOfAny is populated
            case shared.ComputeSnapshotMappedTypeStr:
                // res.ComputeSnapshot.Mapped.Str is populated
            case shared.ComputeSnapshotMappedTypeNumber:
                // res.ComputeSnapshot.Mapped.Number is populated
            case shared.ComputeSnapshotMappedTypeBoolean:
                // res.ComputeSnapshot.Mapped.Boolean is populated
            case shared.ComputeSnapshotMappedTypeArrayOfComputeSnapshot5:
                // res.ComputeSnapshot.Mapped.ArrayOfComputeSnapshot5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.UpdateComputeSnapshotRequest](../../pkg/models/operations/updatecomputesnapshotrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.UpdateComputeSnapshotResponse](../../pkg/models/operations/updatecomputesnapshotresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateComputeTemplate

Updates the ComputeTemplate identified by `id`. Provide the unified ComputeTemplate fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateComputeTemplate" method="put" path="/compute/{connection_id}/template/{id}" example="compute_template" -->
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

    res, err := s.Compute.UpdateComputeTemplate(ctx, operations.UpdateComputeTemplateRequest{
        ComputeTemplate: shared.ComputeTemplate{
            CPUCount: unifiedgosdk.Pointer[float64](4.0),
            CreatedAt: types.MustNewTimeFromString("2023-02-23T03:28:59.864Z"),
            DiskMb: unifiedgosdk.Pointer[float64](10240.0),
            Dockerfile: unifiedgosdk.Pointer("FROM ubuntu:24.04\nRUN apt-get update"),
            GpuCount: unifiedgosdk.Pointer[float64](2.0),
            GpuModel: shared.ComputeTemplateGpuModelNvidiaGh200.ToPointer(),
            ID: unifiedgosdk.Pointer("fe2df1ea-7c99-494d-b31b-657e9166f4f3"),
            Image: unifiedgosdk.Pointer("jaunty-tarragon/demum:5.2"),
            IsPublic: unifiedgosdk.Pointer(false),
            LastUsedAt: types.MustNewTimeFromString("2026-05-18T07:40:28.865Z"),
            MemoryMb: unifiedgosdk.Pointer[float64](8192.0),
            Metadata: []shared.ComputeMetadata{},
            Name: unifiedgosdk.Pointer("online-matrix"),
            Ports: []float64{
                8080.0,
            },
            Status: shared.ComputeTemplateStatusOther.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2025-03-20T07:35:53.768Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeTemplate != nil {
        switch res.ComputeTemplate.Mapped.Type {
            case shared.ComputeTemplateMappedTypeMapOfAny:
                // res.ComputeTemplate.Mapped.MapOfAny is populated
            case shared.ComputeTemplateMappedTypeStr:
                // res.ComputeTemplate.Mapped.Str is populated
            case shared.ComputeTemplateMappedTypeNumber:
                // res.ComputeTemplate.Mapped.Number is populated
            case shared.ComputeTemplateMappedTypeBoolean:
                // res.ComputeTemplate.Mapped.Boolean is populated
            case shared.ComputeTemplateMappedTypeArrayOfComputeTemplate5:
                // res.ComputeTemplate.Mapped.ArrayOfComputeTemplate5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.UpdateComputeTemplateRequest](../../pkg/models/operations/updatecomputetemplaterequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.UpdateComputeTemplateResponse](../../pkg/models/operations/updatecomputetemplateresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateComputeVolume

Updates the ComputeVolume identified by `id`. Provide the unified ComputeVolume fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateComputeVolume" method="put" path="/compute/{connection_id}/volume/{id}" example="compute_volume" -->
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

    res, err := s.Compute.UpdateComputeVolume(ctx, operations.UpdateComputeVolumeRequest{
        ComputeVolume: shared.ComputeVolume{
            CreatedAt: types.MustNewTimeFromString("2022-11-15T15:12:48.055Z"),
            ID: unifiedgosdk.Pointer("0265657b-a294-48ac-b0d3-c8b149ec401f"),
            InstanceIds: []string{},
            Metadata: []shared.ComputeMetadata{},
            Name: unifiedgosdk.Pointer("vol-accommodo"),
            SizeMb: unifiedgosdk.Pointer[float64](1024000.0),
            Status: shared.ComputeVolumeStatusOther.ToPointer(),
            Type: shared.ComputeVolumeTypeHighPerformance.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2024-03-01T14:57:37.029Z"),
            UsedMb: unifiedgosdk.Pointer[float64](524986.0),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ComputeVolume != nil {
        switch res.ComputeVolume.Mapped.Type {
            case shared.ComputeVolumeMappedTypeMapOfAny:
                // res.ComputeVolume.Mapped.MapOfAny is populated
            case shared.ComputeVolumeMappedTypeStr:
                // res.ComputeVolume.Mapped.Str is populated
            case shared.ComputeVolumeMappedTypeNumber:
                // res.ComputeVolume.Mapped.Number is populated
            case shared.ComputeVolumeMappedTypeBoolean:
                // res.ComputeVolume.Mapped.Boolean is populated
            case shared.ComputeVolumeMappedTypeArrayOfComputeVolume5:
                // res.ComputeVolume.Mapped.ArrayOfComputeVolume5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.UpdateComputeVolumeRequest](../../pkg/models/operations/updatecomputevolumerequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.UpdateComputeVolumeResponse](../../pkg/models/operations/updatecomputevolumeresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |