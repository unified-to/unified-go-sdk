# Cdp

## Overview

### Available Operations

* [CreateCdpActivation](#createcdpactivation) - Create an activation
* [CreateCdpDestination](#createcdpdestination) - Create a destination
* [CreateCdpEvent](#createcdpevent) - Create an event
* [CreateCdpProfile](#createcdpprofile) - Create a profile
* [CreateCdpSegment](#createcdpsegment) - Create a segment
* [CreateCdpSource](#createcdpsource) - Create a source
* [GetCdpActivation](#getcdpactivation) - Retrieve an activation
* [GetCdpDestination](#getcdpdestination) - Retrieve a destination
* [GetCdpEvent](#getcdpevent) - Retrieve an event
* [GetCdpProfile](#getcdpprofile) - Retrieve a profile
* [GetCdpSegment](#getcdpsegment) - Retrieve a segment
* [GetCdpSource](#getcdpsource) - Retrieve a source
* [ListCdpActivations](#listcdpactivations) - List all activations
* [ListCdpDestinations](#listcdpdestinations) - List all destinations
* [ListCdpEvents](#listcdpevents) - List all events
* [ListCdpProfiles](#listcdpprofiles) - List all profiles
* [ListCdpSegments](#listcdpsegments) - List all segments
* [ListCdpSources](#listcdpsources) - List all sources
* [PatchCdpActivation](#patchcdpactivation) - Update an activation
* [PatchCdpDestination](#patchcdpdestination) - Update a destination
* [PatchCdpEvent](#patchcdpevent) - Update an event
* [PatchCdpProfile](#patchcdpprofile) - Update a profile
* [PatchCdpSegment](#patchcdpsegment) - Update a segment
* [PatchCdpSource](#patchcdpsource) - Update a source
* [RemoveCdpActivation](#removecdpactivation) - Remove an activation
* [RemoveCdpDestination](#removecdpdestination) - Remove a destination
* [RemoveCdpEvent](#removecdpevent) - Remove an event
* [RemoveCdpProfile](#removecdpprofile) - Remove a profile
* [RemoveCdpSegment](#removecdpsegment) - Remove a segment
* [RemoveCdpSource](#removecdpsource) - Remove a source
* [UpdateCdpActivation](#updatecdpactivation) - Update an activation
* [UpdateCdpDestination](#updatecdpdestination) - Update a destination
* [UpdateCdpEvent](#updatecdpevent) - Update an event
* [UpdateCdpProfile](#updatecdpprofile) - Update a profile
* [UpdateCdpSegment](#updatecdpsegment) - Update a segment
* [UpdateCdpSource](#updatecdpsource) - Update a source

## CreateCdpActivation

Creates a CdpActivation. Provide the unified CdpActivation fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created CdpActivation.

### Example Usage

<!-- UsageSnippet language="go" operationID="createCdpActivation" method="post" path="/cdp/{connection_id}/activation" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Cdp.CreateCdpActivation(ctx, operations.CreateCdpActivationRequest{
        CdpActivation: shared.CdpActivation{},
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpActivation != nil {
        switch res.CdpActivation.Mapped.Type {
            case shared.CdpActivationMappedTypeMapOfAny:
                // res.CdpActivation.Mapped.MapOfAny is populated
            case shared.CdpActivationMappedTypeStr:
                // res.CdpActivation.Mapped.Str is populated
            case shared.CdpActivationMappedTypeNumber:
                // res.CdpActivation.Mapped.Number is populated
            case shared.CdpActivationMappedTypeBoolean:
                // res.CdpActivation.Mapped.Boolean is populated
            case shared.CdpActivationMappedTypeArrayOfCdpActivation5:
                // res.CdpActivation.Mapped.ArrayOfCdpActivation5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.CreateCdpActivationRequest](../../pkg/models/operations/createcdpactivationrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.CreateCdpActivationResponse](../../pkg/models/operations/createcdpactivationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreateCdpDestination

Creates a CdpDestination. Provide the unified CdpDestination fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created CdpDestination.

### Example Usage

<!-- UsageSnippet language="go" operationID="createCdpDestination" method="post" path="/cdp/{connection_id}/destination" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Cdp.CreateCdpDestination(ctx, operations.CreateCdpDestinationRequest{
        CdpDestination: shared.CdpDestination{},
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpDestination != nil {
        switch res.CdpDestination.Mapped.Type {
            case shared.CdpDestinationMappedTypeMapOfAny:
                // res.CdpDestination.Mapped.MapOfAny is populated
            case shared.CdpDestinationMappedTypeStr:
                // res.CdpDestination.Mapped.Str is populated
            case shared.CdpDestinationMappedTypeNumber:
                // res.CdpDestination.Mapped.Number is populated
            case shared.CdpDestinationMappedTypeBoolean:
                // res.CdpDestination.Mapped.Boolean is populated
            case shared.CdpDestinationMappedTypeArrayOfCdpDestination5:
                // res.CdpDestination.Mapped.ArrayOfCdpDestination5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.CreateCdpDestinationRequest](../../pkg/models/operations/createcdpdestinationrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.CreateCdpDestinationResponse](../../pkg/models/operations/createcdpdestinationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreateCdpEvent

Creates a CdpEvent. Provide the unified CdpEvent fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created CdpEvent.

### Example Usage

<!-- UsageSnippet language="go" operationID="createCdpEvent" method="post" path="/cdp/{connection_id}/event" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Cdp.CreateCdpEvent(ctx, operations.CreateCdpEventRequest{
        CdpEvent: shared.CdpEvent{},
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpEvent != nil {
        switch res.CdpEvent.Mapped.Type {
            case shared.CdpEventMappedTypeMapOfAny:
                // res.CdpEvent.Mapped.MapOfAny is populated
            case shared.CdpEventMappedTypeStr:
                // res.CdpEvent.Mapped.Str is populated
            case shared.CdpEventMappedTypeNumber:
                // res.CdpEvent.Mapped.Number is populated
            case shared.CdpEventMappedTypeBoolean:
                // res.CdpEvent.Mapped.Boolean is populated
            case shared.CdpEventMappedTypeArrayOfCdpEvent5:
                // res.CdpEvent.Mapped.ArrayOfCdpEvent5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.CreateCdpEventRequest](../../pkg/models/operations/createcdpeventrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.CreateCdpEventResponse](../../pkg/models/operations/createcdpeventresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreateCdpProfile

Creates a CdpProfile. Provide the unified CdpProfile fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created CdpProfile.

### Example Usage

<!-- UsageSnippet language="go" operationID="createCdpProfile" method="post" path="/cdp/{connection_id}/profile" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Cdp.CreateCdpProfile(ctx, operations.CreateCdpProfileRequest{
        CdpProfile: shared.CdpProfile{},
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpProfile != nil {
        switch res.CdpProfile.Mapped.Type {
            case shared.CdpProfileMappedTypeMapOfAny:
                // res.CdpProfile.Mapped.MapOfAny is populated
            case shared.CdpProfileMappedTypeStr:
                // res.CdpProfile.Mapped.Str is populated
            case shared.CdpProfileMappedTypeNumber:
                // res.CdpProfile.Mapped.Number is populated
            case shared.CdpProfileMappedTypeBoolean:
                // res.CdpProfile.Mapped.Boolean is populated
            case shared.CdpProfileMappedTypeArrayOfCdpProfile5:
                // res.CdpProfile.Mapped.ArrayOfCdpProfile5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.CreateCdpProfileRequest](../../pkg/models/operations/createcdpprofilerequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.CreateCdpProfileResponse](../../pkg/models/operations/createcdpprofileresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreateCdpSegment

Creates a CdpSegment. Provide the unified CdpSegment fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created CdpSegment.

### Example Usage

<!-- UsageSnippet language="go" operationID="createCdpSegment" method="post" path="/cdp/{connection_id}/segment" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Cdp.CreateCdpSegment(ctx, operations.CreateCdpSegmentRequest{
        CdpSegment: shared.CdpSegment{},
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpSegment != nil {
        switch res.CdpSegment.Mapped.Type {
            case shared.CdpSegmentMappedTypeMapOfAny:
                // res.CdpSegment.Mapped.MapOfAny is populated
            case shared.CdpSegmentMappedTypeStr:
                // res.CdpSegment.Mapped.Str is populated
            case shared.CdpSegmentMappedTypeNumber:
                // res.CdpSegment.Mapped.Number is populated
            case shared.CdpSegmentMappedTypeBoolean:
                // res.CdpSegment.Mapped.Boolean is populated
            case shared.CdpSegmentMappedTypeArrayOfCdpSegment5:
                // res.CdpSegment.Mapped.ArrayOfCdpSegment5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.CreateCdpSegmentRequest](../../pkg/models/operations/createcdpsegmentrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.CreateCdpSegmentResponse](../../pkg/models/operations/createcdpsegmentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreateCdpSource

Creates a CdpSource. Provide the unified CdpSource fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created CdpSource.

### Example Usage

<!-- UsageSnippet language="go" operationID="createCdpSource" method="post" path="/cdp/{connection_id}/source" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Cdp.CreateCdpSource(ctx, operations.CreateCdpSourceRequest{
        CdpSource: shared.CdpSource{},
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpSource != nil {
        switch res.CdpSource.Mapped.Type {
            case shared.CdpSourceMappedTypeMapOfAny:
                // res.CdpSource.Mapped.MapOfAny is populated
            case shared.CdpSourceMappedTypeStr:
                // res.CdpSource.Mapped.Str is populated
            case shared.CdpSourceMappedTypeNumber:
                // res.CdpSource.Mapped.Number is populated
            case shared.CdpSourceMappedTypeBoolean:
                // res.CdpSource.Mapped.Boolean is populated
            case shared.CdpSourceMappedTypeArrayOfCdpSource5:
                // res.CdpSource.Mapped.ArrayOfCdpSource5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.CreateCdpSourceRequest](../../pkg/models/operations/createcdpsourcerequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.CreateCdpSourceResponse](../../pkg/models/operations/createcdpsourceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetCdpActivation

Retrieves a single CdpActivation by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getCdpActivation" method="get" path="/cdp/{connection_id}/activation/{id}" -->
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

    res, err := s.Cdp.GetCdpActivation(ctx, operations.GetCdpActivationRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpActivation != nil {
        switch res.CdpActivation.Mapped.Type {
            case shared.CdpActivationMappedTypeMapOfAny:
                // res.CdpActivation.Mapped.MapOfAny is populated
            case shared.CdpActivationMappedTypeStr:
                // res.CdpActivation.Mapped.Str is populated
            case shared.CdpActivationMappedTypeNumber:
                // res.CdpActivation.Mapped.Number is populated
            case shared.CdpActivationMappedTypeBoolean:
                // res.CdpActivation.Mapped.Boolean is populated
            case shared.CdpActivationMappedTypeArrayOfCdpActivation5:
                // res.CdpActivation.Mapped.ArrayOfCdpActivation5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.GetCdpActivationRequest](../../pkg/models/operations/getcdpactivationrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.GetCdpActivationResponse](../../pkg/models/operations/getcdpactivationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetCdpDestination

Retrieves a single CdpDestination by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getCdpDestination" method="get" path="/cdp/{connection_id}/destination/{id}" -->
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

    res, err := s.Cdp.GetCdpDestination(ctx, operations.GetCdpDestinationRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpDestination != nil {
        switch res.CdpDestination.Mapped.Type {
            case shared.CdpDestinationMappedTypeMapOfAny:
                // res.CdpDestination.Mapped.MapOfAny is populated
            case shared.CdpDestinationMappedTypeStr:
                // res.CdpDestination.Mapped.Str is populated
            case shared.CdpDestinationMappedTypeNumber:
                // res.CdpDestination.Mapped.Number is populated
            case shared.CdpDestinationMappedTypeBoolean:
                // res.CdpDestination.Mapped.Boolean is populated
            case shared.CdpDestinationMappedTypeArrayOfCdpDestination5:
                // res.CdpDestination.Mapped.ArrayOfCdpDestination5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.GetCdpDestinationRequest](../../pkg/models/operations/getcdpdestinationrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.GetCdpDestinationResponse](../../pkg/models/operations/getcdpdestinationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetCdpEvent

Retrieves a single CdpEvent by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getCdpEvent" method="get" path="/cdp/{connection_id}/event/{id}" -->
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

    res, err := s.Cdp.GetCdpEvent(ctx, operations.GetCdpEventRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpEvent != nil {
        switch res.CdpEvent.Mapped.Type {
            case shared.CdpEventMappedTypeMapOfAny:
                // res.CdpEvent.Mapped.MapOfAny is populated
            case shared.CdpEventMappedTypeStr:
                // res.CdpEvent.Mapped.Str is populated
            case shared.CdpEventMappedTypeNumber:
                // res.CdpEvent.Mapped.Number is populated
            case shared.CdpEventMappedTypeBoolean:
                // res.CdpEvent.Mapped.Boolean is populated
            case shared.CdpEventMappedTypeArrayOfCdpEvent5:
                // res.CdpEvent.Mapped.ArrayOfCdpEvent5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `ctx`                                                                              | [context.Context](https://pkg.go.dev/context#Context)                              | :heavy_check_mark:                                                                 | The context to use for the request.                                                |
| `request`                                                                          | [operations.GetCdpEventRequest](../../pkg/models/operations/getcdpeventrequest.md) | :heavy_check_mark:                                                                 | The request object to use for the request.                                         |
| `opts`                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                       | :heavy_minus_sign:                                                                 | The options for this request.                                                      |

### Response

**[*operations.GetCdpEventResponse](../../pkg/models/operations/getcdpeventresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetCdpProfile

Retrieves a single CdpProfile by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getCdpProfile" method="get" path="/cdp/{connection_id}/profile/{id}" -->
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

    res, err := s.Cdp.GetCdpProfile(ctx, operations.GetCdpProfileRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpProfile != nil {
        switch res.CdpProfile.Mapped.Type {
            case shared.CdpProfileMappedTypeMapOfAny:
                // res.CdpProfile.Mapped.MapOfAny is populated
            case shared.CdpProfileMappedTypeStr:
                // res.CdpProfile.Mapped.Str is populated
            case shared.CdpProfileMappedTypeNumber:
                // res.CdpProfile.Mapped.Number is populated
            case shared.CdpProfileMappedTypeBoolean:
                // res.CdpProfile.Mapped.Boolean is populated
            case shared.CdpProfileMappedTypeArrayOfCdpProfile5:
                // res.CdpProfile.Mapped.ArrayOfCdpProfile5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `ctx`                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                  | :heavy_check_mark:                                                                     | The context to use for the request.                                                    |
| `request`                                                                              | [operations.GetCdpProfileRequest](../../pkg/models/operations/getcdpprofilerequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `opts`                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                           | :heavy_minus_sign:                                                                     | The options for this request.                                                          |

### Response

**[*operations.GetCdpProfileResponse](../../pkg/models/operations/getcdpprofileresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetCdpSegment

Retrieves a single CdpSegment by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getCdpSegment" method="get" path="/cdp/{connection_id}/segment/{id}" -->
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

    res, err := s.Cdp.GetCdpSegment(ctx, operations.GetCdpSegmentRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpSegment != nil {
        switch res.CdpSegment.Mapped.Type {
            case shared.CdpSegmentMappedTypeMapOfAny:
                // res.CdpSegment.Mapped.MapOfAny is populated
            case shared.CdpSegmentMappedTypeStr:
                // res.CdpSegment.Mapped.Str is populated
            case shared.CdpSegmentMappedTypeNumber:
                // res.CdpSegment.Mapped.Number is populated
            case shared.CdpSegmentMappedTypeBoolean:
                // res.CdpSegment.Mapped.Boolean is populated
            case shared.CdpSegmentMappedTypeArrayOfCdpSegment5:
                // res.CdpSegment.Mapped.ArrayOfCdpSegment5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `ctx`                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                  | :heavy_check_mark:                                                                     | The context to use for the request.                                                    |
| `request`                                                                              | [operations.GetCdpSegmentRequest](../../pkg/models/operations/getcdpsegmentrequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `opts`                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                           | :heavy_minus_sign:                                                                     | The options for this request.                                                          |

### Response

**[*operations.GetCdpSegmentResponse](../../pkg/models/operations/getcdpsegmentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetCdpSource

Retrieves a single CdpSource by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getCdpSource" method="get" path="/cdp/{connection_id}/source/{id}" -->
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

    res, err := s.Cdp.GetCdpSource(ctx, operations.GetCdpSourceRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpSource != nil {
        switch res.CdpSource.Mapped.Type {
            case shared.CdpSourceMappedTypeMapOfAny:
                // res.CdpSource.Mapped.MapOfAny is populated
            case shared.CdpSourceMappedTypeStr:
                // res.CdpSource.Mapped.Str is populated
            case shared.CdpSourceMappedTypeNumber:
                // res.CdpSource.Mapped.Number is populated
            case shared.CdpSourceMappedTypeBoolean:
                // res.CdpSource.Mapped.Boolean is populated
            case shared.CdpSourceMappedTypeArrayOfCdpSource5:
                // res.CdpSource.Mapped.ArrayOfCdpSource5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                            | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `ctx`                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                | :heavy_check_mark:                                                                   | The context to use for the request.                                                  |
| `request`                                                                            | [operations.GetCdpSourceRequest](../../pkg/models/operations/getcdpsourcerequest.md) | :heavy_check_mark:                                                                   | The request object to use for the request.                                           |
| `opts`                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                         | :heavy_minus_sign:                                                                   | The options for this request.                                                        |

### Response

**[*operations.GetCdpSourceResponse](../../pkg/models/operations/getcdpsourceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListCdpActivations

Returns a list of CdpActivations. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listCdpActivations" method="get" path="/cdp/{connection_id}/activation" -->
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

    res, err := s.Cdp.ListCdpActivations(ctx, operations.ListCdpActivationsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpActivations != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.ListCdpActivationsRequest](../../pkg/models/operations/listcdpactivationsrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.ListCdpActivationsResponse](../../pkg/models/operations/listcdpactivationsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListCdpDestinations

Returns a list of CdpDestinations. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listCdpDestinations" method="get" path="/cdp/{connection_id}/destination" -->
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

    res, err := s.Cdp.ListCdpDestinations(ctx, operations.ListCdpDestinationsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpDestinations != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.ListCdpDestinationsRequest](../../pkg/models/operations/listcdpdestinationsrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.ListCdpDestinationsResponse](../../pkg/models/operations/listcdpdestinationsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListCdpEvents

Returns a list of CdpEvents. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listCdpEvents" method="get" path="/cdp/{connection_id}/event" -->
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

    res, err := s.Cdp.ListCdpEvents(ctx, operations.ListCdpEventsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpEvents != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `ctx`                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                  | :heavy_check_mark:                                                                     | The context to use for the request.                                                    |
| `request`                                                                              | [operations.ListCdpEventsRequest](../../pkg/models/operations/listcdpeventsrequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `opts`                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                           | :heavy_minus_sign:                                                                     | The options for this request.                                                          |

### Response

**[*operations.ListCdpEventsResponse](../../pkg/models/operations/listcdpeventsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListCdpProfiles

Returns a list of CdpProfiles. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listCdpProfiles" method="get" path="/cdp/{connection_id}/profile" -->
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

    res, err := s.Cdp.ListCdpProfiles(ctx, operations.ListCdpProfilesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpProfiles != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.ListCdpProfilesRequest](../../pkg/models/operations/listcdpprofilesrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.ListCdpProfilesResponse](../../pkg/models/operations/listcdpprofilesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListCdpSegments

Returns a list of CdpSegments. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listCdpSegments" method="get" path="/cdp/{connection_id}/segment" -->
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

    res, err := s.Cdp.ListCdpSegments(ctx, operations.ListCdpSegmentsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpSegments != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.ListCdpSegmentsRequest](../../pkg/models/operations/listcdpsegmentsrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.ListCdpSegmentsResponse](../../pkg/models/operations/listcdpsegmentsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListCdpSources

Returns a list of CdpSources. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listCdpSources" method="get" path="/cdp/{connection_id}/source" -->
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

    res, err := s.Cdp.ListCdpSources(ctx, operations.ListCdpSourcesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpSources != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.ListCdpSourcesRequest](../../pkg/models/operations/listcdpsourcesrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.ListCdpSourcesResponse](../../pkg/models/operations/listcdpsourcesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchCdpActivation

Updates the CdpActivation identified by `id`. Provide the unified CdpActivation fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchCdpActivation" method="patch" path="/cdp/{connection_id}/activation/{id}" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Cdp.PatchCdpActivation(ctx, operations.PatchCdpActivationRequest{
        CdpActivation: shared.CdpActivation{},
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpActivation != nil {
        switch res.CdpActivation.Mapped.Type {
            case shared.CdpActivationMappedTypeMapOfAny:
                // res.CdpActivation.Mapped.MapOfAny is populated
            case shared.CdpActivationMappedTypeStr:
                // res.CdpActivation.Mapped.Str is populated
            case shared.CdpActivationMappedTypeNumber:
                // res.CdpActivation.Mapped.Number is populated
            case shared.CdpActivationMappedTypeBoolean:
                // res.CdpActivation.Mapped.Boolean is populated
            case shared.CdpActivationMappedTypeArrayOfCdpActivation5:
                // res.CdpActivation.Mapped.ArrayOfCdpActivation5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.PatchCdpActivationRequest](../../pkg/models/operations/patchcdpactivationrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.PatchCdpActivationResponse](../../pkg/models/operations/patchcdpactivationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchCdpDestination

Updates the CdpDestination identified by `id`. Provide the unified CdpDestination fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchCdpDestination" method="patch" path="/cdp/{connection_id}/destination/{id}" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Cdp.PatchCdpDestination(ctx, operations.PatchCdpDestinationRequest{
        CdpDestination: shared.CdpDestination{},
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpDestination != nil {
        switch res.CdpDestination.Mapped.Type {
            case shared.CdpDestinationMappedTypeMapOfAny:
                // res.CdpDestination.Mapped.MapOfAny is populated
            case shared.CdpDestinationMappedTypeStr:
                // res.CdpDestination.Mapped.Str is populated
            case shared.CdpDestinationMappedTypeNumber:
                // res.CdpDestination.Mapped.Number is populated
            case shared.CdpDestinationMappedTypeBoolean:
                // res.CdpDestination.Mapped.Boolean is populated
            case shared.CdpDestinationMappedTypeArrayOfCdpDestination5:
                // res.CdpDestination.Mapped.ArrayOfCdpDestination5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.PatchCdpDestinationRequest](../../pkg/models/operations/patchcdpdestinationrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.PatchCdpDestinationResponse](../../pkg/models/operations/patchcdpdestinationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchCdpEvent

Updates the CdpEvent identified by `id`. Provide the unified CdpEvent fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchCdpEvent" method="patch" path="/cdp/{connection_id}/event/{id}" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Cdp.PatchCdpEvent(ctx, operations.PatchCdpEventRequest{
        CdpEvent: shared.CdpEvent{},
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpEvent != nil {
        switch res.CdpEvent.Mapped.Type {
            case shared.CdpEventMappedTypeMapOfAny:
                // res.CdpEvent.Mapped.MapOfAny is populated
            case shared.CdpEventMappedTypeStr:
                // res.CdpEvent.Mapped.Str is populated
            case shared.CdpEventMappedTypeNumber:
                // res.CdpEvent.Mapped.Number is populated
            case shared.CdpEventMappedTypeBoolean:
                // res.CdpEvent.Mapped.Boolean is populated
            case shared.CdpEventMappedTypeArrayOfCdpEvent5:
                // res.CdpEvent.Mapped.ArrayOfCdpEvent5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `ctx`                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                  | :heavy_check_mark:                                                                     | The context to use for the request.                                                    |
| `request`                                                                              | [operations.PatchCdpEventRequest](../../pkg/models/operations/patchcdpeventrequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `opts`                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                           | :heavy_minus_sign:                                                                     | The options for this request.                                                          |

### Response

**[*operations.PatchCdpEventResponse](../../pkg/models/operations/patchcdpeventresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchCdpProfile

Updates the CdpProfile identified by `id`. Provide the unified CdpProfile fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchCdpProfile" method="patch" path="/cdp/{connection_id}/profile/{id}" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Cdp.PatchCdpProfile(ctx, operations.PatchCdpProfileRequest{
        CdpProfile: shared.CdpProfile{},
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpProfile != nil {
        switch res.CdpProfile.Mapped.Type {
            case shared.CdpProfileMappedTypeMapOfAny:
                // res.CdpProfile.Mapped.MapOfAny is populated
            case shared.CdpProfileMappedTypeStr:
                // res.CdpProfile.Mapped.Str is populated
            case shared.CdpProfileMappedTypeNumber:
                // res.CdpProfile.Mapped.Number is populated
            case shared.CdpProfileMappedTypeBoolean:
                // res.CdpProfile.Mapped.Boolean is populated
            case shared.CdpProfileMappedTypeArrayOfCdpProfile5:
                // res.CdpProfile.Mapped.ArrayOfCdpProfile5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.PatchCdpProfileRequest](../../pkg/models/operations/patchcdpprofilerequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.PatchCdpProfileResponse](../../pkg/models/operations/patchcdpprofileresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchCdpSegment

Updates the CdpSegment identified by `id`. Provide the unified CdpSegment fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchCdpSegment" method="patch" path="/cdp/{connection_id}/segment/{id}" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Cdp.PatchCdpSegment(ctx, operations.PatchCdpSegmentRequest{
        CdpSegment: shared.CdpSegment{},
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpSegment != nil {
        switch res.CdpSegment.Mapped.Type {
            case shared.CdpSegmentMappedTypeMapOfAny:
                // res.CdpSegment.Mapped.MapOfAny is populated
            case shared.CdpSegmentMappedTypeStr:
                // res.CdpSegment.Mapped.Str is populated
            case shared.CdpSegmentMappedTypeNumber:
                // res.CdpSegment.Mapped.Number is populated
            case shared.CdpSegmentMappedTypeBoolean:
                // res.CdpSegment.Mapped.Boolean is populated
            case shared.CdpSegmentMappedTypeArrayOfCdpSegment5:
                // res.CdpSegment.Mapped.ArrayOfCdpSegment5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.PatchCdpSegmentRequest](../../pkg/models/operations/patchcdpsegmentrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.PatchCdpSegmentResponse](../../pkg/models/operations/patchcdpsegmentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchCdpSource

Updates the CdpSource identified by `id`. Provide the unified CdpSource fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchCdpSource" method="patch" path="/cdp/{connection_id}/source/{id}" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Cdp.PatchCdpSource(ctx, operations.PatchCdpSourceRequest{
        CdpSource: shared.CdpSource{},
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpSource != nil {
        switch res.CdpSource.Mapped.Type {
            case shared.CdpSourceMappedTypeMapOfAny:
                // res.CdpSource.Mapped.MapOfAny is populated
            case shared.CdpSourceMappedTypeStr:
                // res.CdpSource.Mapped.Str is populated
            case shared.CdpSourceMappedTypeNumber:
                // res.CdpSource.Mapped.Number is populated
            case shared.CdpSourceMappedTypeBoolean:
                // res.CdpSource.Mapped.Boolean is populated
            case shared.CdpSourceMappedTypeArrayOfCdpSource5:
                // res.CdpSource.Mapped.ArrayOfCdpSource5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.PatchCdpSourceRequest](../../pkg/models/operations/patchcdpsourcerequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.PatchCdpSourceResponse](../../pkg/models/operations/patchcdpsourceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveCdpActivation

Deletes the CdpActivation identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeCdpActivation" method="delete" path="/cdp/{connection_id}/activation/{id}" -->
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

    res, err := s.Cdp.RemoveCdpActivation(ctx, operations.RemoveCdpActivationRequest{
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
| `request`                                                                                          | [operations.RemoveCdpActivationRequest](../../pkg/models/operations/removecdpactivationrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.RemoveCdpActivationResponse](../../pkg/models/operations/removecdpactivationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveCdpDestination

Deletes the CdpDestination identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeCdpDestination" method="delete" path="/cdp/{connection_id}/destination/{id}" -->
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

    res, err := s.Cdp.RemoveCdpDestination(ctx, operations.RemoveCdpDestinationRequest{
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
| `request`                                                                                            | [operations.RemoveCdpDestinationRequest](../../pkg/models/operations/removecdpdestinationrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.RemoveCdpDestinationResponse](../../pkg/models/operations/removecdpdestinationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveCdpEvent

Deletes the CdpEvent identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeCdpEvent" method="delete" path="/cdp/{connection_id}/event/{id}" -->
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

    res, err := s.Cdp.RemoveCdpEvent(ctx, operations.RemoveCdpEventRequest{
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

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.RemoveCdpEventRequest](../../pkg/models/operations/removecdpeventrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.RemoveCdpEventResponse](../../pkg/models/operations/removecdpeventresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveCdpProfile

Deletes the CdpProfile identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeCdpProfile" method="delete" path="/cdp/{connection_id}/profile/{id}" -->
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

    res, err := s.Cdp.RemoveCdpProfile(ctx, operations.RemoveCdpProfileRequest{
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
| `request`                                                                                    | [operations.RemoveCdpProfileRequest](../../pkg/models/operations/removecdpprofilerequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.RemoveCdpProfileResponse](../../pkg/models/operations/removecdpprofileresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveCdpSegment

Deletes the CdpSegment identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeCdpSegment" method="delete" path="/cdp/{connection_id}/segment/{id}" -->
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

    res, err := s.Cdp.RemoveCdpSegment(ctx, operations.RemoveCdpSegmentRequest{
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
| `request`                                                                                    | [operations.RemoveCdpSegmentRequest](../../pkg/models/operations/removecdpsegmentrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.RemoveCdpSegmentResponse](../../pkg/models/operations/removecdpsegmentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveCdpSource

Deletes the CdpSource identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeCdpSource" method="delete" path="/cdp/{connection_id}/source/{id}" -->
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

    res, err := s.Cdp.RemoveCdpSource(ctx, operations.RemoveCdpSourceRequest{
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

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.RemoveCdpSourceRequest](../../pkg/models/operations/removecdpsourcerequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.RemoveCdpSourceResponse](../../pkg/models/operations/removecdpsourceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateCdpActivation

Updates the CdpActivation identified by `id`. Provide the unified CdpActivation fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateCdpActivation" method="put" path="/cdp/{connection_id}/activation/{id}" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Cdp.UpdateCdpActivation(ctx, operations.UpdateCdpActivationRequest{
        CdpActivation: shared.CdpActivation{},
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpActivation != nil {
        switch res.CdpActivation.Mapped.Type {
            case shared.CdpActivationMappedTypeMapOfAny:
                // res.CdpActivation.Mapped.MapOfAny is populated
            case shared.CdpActivationMappedTypeStr:
                // res.CdpActivation.Mapped.Str is populated
            case shared.CdpActivationMappedTypeNumber:
                // res.CdpActivation.Mapped.Number is populated
            case shared.CdpActivationMappedTypeBoolean:
                // res.CdpActivation.Mapped.Boolean is populated
            case shared.CdpActivationMappedTypeArrayOfCdpActivation5:
                // res.CdpActivation.Mapped.ArrayOfCdpActivation5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.UpdateCdpActivationRequest](../../pkg/models/operations/updatecdpactivationrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.UpdateCdpActivationResponse](../../pkg/models/operations/updatecdpactivationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateCdpDestination

Updates the CdpDestination identified by `id`. Provide the unified CdpDestination fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateCdpDestination" method="put" path="/cdp/{connection_id}/destination/{id}" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Cdp.UpdateCdpDestination(ctx, operations.UpdateCdpDestinationRequest{
        CdpDestination: shared.CdpDestination{},
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpDestination != nil {
        switch res.CdpDestination.Mapped.Type {
            case shared.CdpDestinationMappedTypeMapOfAny:
                // res.CdpDestination.Mapped.MapOfAny is populated
            case shared.CdpDestinationMappedTypeStr:
                // res.CdpDestination.Mapped.Str is populated
            case shared.CdpDestinationMappedTypeNumber:
                // res.CdpDestination.Mapped.Number is populated
            case shared.CdpDestinationMappedTypeBoolean:
                // res.CdpDestination.Mapped.Boolean is populated
            case shared.CdpDestinationMappedTypeArrayOfCdpDestination5:
                // res.CdpDestination.Mapped.ArrayOfCdpDestination5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.UpdateCdpDestinationRequest](../../pkg/models/operations/updatecdpdestinationrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.UpdateCdpDestinationResponse](../../pkg/models/operations/updatecdpdestinationresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateCdpEvent

Updates the CdpEvent identified by `id`. Provide the unified CdpEvent fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateCdpEvent" method="put" path="/cdp/{connection_id}/event/{id}" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Cdp.UpdateCdpEvent(ctx, operations.UpdateCdpEventRequest{
        CdpEvent: shared.CdpEvent{},
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpEvent != nil {
        switch res.CdpEvent.Mapped.Type {
            case shared.CdpEventMappedTypeMapOfAny:
                // res.CdpEvent.Mapped.MapOfAny is populated
            case shared.CdpEventMappedTypeStr:
                // res.CdpEvent.Mapped.Str is populated
            case shared.CdpEventMappedTypeNumber:
                // res.CdpEvent.Mapped.Number is populated
            case shared.CdpEventMappedTypeBoolean:
                // res.CdpEvent.Mapped.Boolean is populated
            case shared.CdpEventMappedTypeArrayOfCdpEvent5:
                // res.CdpEvent.Mapped.ArrayOfCdpEvent5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.UpdateCdpEventRequest](../../pkg/models/operations/updatecdpeventrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.UpdateCdpEventResponse](../../pkg/models/operations/updatecdpeventresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateCdpProfile

Updates the CdpProfile identified by `id`. Provide the unified CdpProfile fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateCdpProfile" method="put" path="/cdp/{connection_id}/profile/{id}" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Cdp.UpdateCdpProfile(ctx, operations.UpdateCdpProfileRequest{
        CdpProfile: shared.CdpProfile{},
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpProfile != nil {
        switch res.CdpProfile.Mapped.Type {
            case shared.CdpProfileMappedTypeMapOfAny:
                // res.CdpProfile.Mapped.MapOfAny is populated
            case shared.CdpProfileMappedTypeStr:
                // res.CdpProfile.Mapped.Str is populated
            case shared.CdpProfileMappedTypeNumber:
                // res.CdpProfile.Mapped.Number is populated
            case shared.CdpProfileMappedTypeBoolean:
                // res.CdpProfile.Mapped.Boolean is populated
            case shared.CdpProfileMappedTypeArrayOfCdpProfile5:
                // res.CdpProfile.Mapped.ArrayOfCdpProfile5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.UpdateCdpProfileRequest](../../pkg/models/operations/updatecdpprofilerequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.UpdateCdpProfileResponse](../../pkg/models/operations/updatecdpprofileresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateCdpSegment

Updates the CdpSegment identified by `id`. Provide the unified CdpSegment fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateCdpSegment" method="put" path="/cdp/{connection_id}/segment/{id}" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Cdp.UpdateCdpSegment(ctx, operations.UpdateCdpSegmentRequest{
        CdpSegment: shared.CdpSegment{},
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpSegment != nil {
        switch res.CdpSegment.Mapped.Type {
            case shared.CdpSegmentMappedTypeMapOfAny:
                // res.CdpSegment.Mapped.MapOfAny is populated
            case shared.CdpSegmentMappedTypeStr:
                // res.CdpSegment.Mapped.Str is populated
            case shared.CdpSegmentMappedTypeNumber:
                // res.CdpSegment.Mapped.Number is populated
            case shared.CdpSegmentMappedTypeBoolean:
                // res.CdpSegment.Mapped.Boolean is populated
            case shared.CdpSegmentMappedTypeArrayOfCdpSegment5:
                // res.CdpSegment.Mapped.ArrayOfCdpSegment5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.UpdateCdpSegmentRequest](../../pkg/models/operations/updatecdpsegmentrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.UpdateCdpSegmentResponse](../../pkg/models/operations/updatecdpsegmentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateCdpSource

Updates the CdpSource identified by `id`. Provide the unified CdpSource fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateCdpSource" method="put" path="/cdp/{connection_id}/source/{id}" -->
```go
package main

import(
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := unifiedgosdk.New(
        unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Cdp.UpdateCdpSource(ctx, operations.UpdateCdpSourceRequest{
        CdpSource: shared.CdpSource{},
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CdpSource != nil {
        switch res.CdpSource.Mapped.Type {
            case shared.CdpSourceMappedTypeMapOfAny:
                // res.CdpSource.Mapped.MapOfAny is populated
            case shared.CdpSourceMappedTypeStr:
                // res.CdpSource.Mapped.Str is populated
            case shared.CdpSourceMappedTypeNumber:
                // res.CdpSource.Mapped.Number is populated
            case shared.CdpSourceMappedTypeBoolean:
                // res.CdpSource.Mapped.Boolean is populated
            case shared.CdpSourceMappedTypeArrayOfCdpSource5:
                // res.CdpSource.Mapped.ArrayOfCdpSource5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.UpdateCdpSourceRequest](../../pkg/models/operations/updatecdpsourcerequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.UpdateCdpSourceResponse](../../pkg/models/operations/updatecdpsourceresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |