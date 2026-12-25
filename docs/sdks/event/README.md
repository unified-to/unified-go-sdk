# Event

## Overview

### Available Operations

* [CreateAnalyticsEvent](#createanalyticsevent) - Create an event
* [CreateCalendarEvent](#createcalendarevent) - Create an event
* [CreateCdpEvent](#createcdpevent) - Create an event
* [CreateCrmEvent](#createcrmevent) - Create an event
* [GetAnalyticsEvent](#getanalyticsevent) - Retrieve an event
* [GetCalendarEvent](#getcalendarevent) - Retrieve an event
* [GetCdpEvent](#getcdpevent) - Retrieve an event
* [GetClubsEvent](#getclubsevent) - Retrieve an event
* [GetCrmEvent](#getcrmevent) - Retrieve an event
* [ListAnalyticsEvents](#listanalyticsevents) - List all events
* [ListCalendarEvents](#listcalendarevents) - List all events
* [ListCdpEvents](#listcdpevents) - List all events
* [ListClubsEvents](#listclubsevents) - List all events
* [ListCrmEvents](#listcrmevents) - List all events
* [PatchCalendarEvent](#patchcalendarevent) - Update an event
* [PatchCdpEvent](#patchcdpevent) - Update an event
* [PatchCrmEvent](#patchcrmevent) - Update an event
* [PatchMessagingEvent](#patchmessagingevent) - Update an event
* [RemoveCalendarEvent](#removecalendarevent) - Remove an event
* [RemoveCdpEvent](#removecdpevent) - Remove an event
* [RemoveCrmEvent](#removecrmevent) - Remove an event
* [UpdateCalendarEvent](#updatecalendarevent) - Update an event
* [UpdateCdpEvent](#updatecdpevent) - Update an event
* [UpdateCrmEvent](#updatecrmevent) - Update an event
* [UpdateMessagingEvent](#updatemessagingevent) - Update an event

## CreateAnalyticsEvent

Creates a AnalyticsEvent. Provide the unified AnalyticsEvent fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AnalyticsEvent.

### Example Usage

<!-- UsageSnippet language="go" operationID="createAnalyticsEvent" method="post" path="/analytics/{connection_id}/event" example="analytics_event" -->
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

    res, err := s.Event.CreateAnalyticsEvent(ctx, operations.CreateAnalyticsEventRequest{
        AnalyticsEvent: shared.AnalyticsEvent{
            CreatedAt: types.MustNewTimeFromString("2023-06-21T03:13:22.954Z"),
            EventType: shared.EventTypeScreenView.ToPointer(),
            ID: unifiedgosdk.Pointer("311ac4dd-c5c3-4f21-bc93-a599c63b16c2"),
            Metadata: map[string]shared.PropertyAnalyticsEventMetadata{
                "key": shared.PropertyAnalyticsEventMetadata{},
            },
            Name: unifiedgosdk.Pointer("page_view"),
            PageURL: unifiedgosdk.Pointer("https://colossal-intellect.info/"),
            UpdatedAt: types.MustNewTimeFromString("2023-09-29T18:37:40.841Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AnalyticsEvent != nil {
        switch res.AnalyticsEvent.Mapped.Type {
            case shared.AnalyticsEventMappedTypeMapOfAny:
                // res.AnalyticsEvent.Mapped.MapOfAny is populated
            case shared.AnalyticsEventMappedTypeStr:
                // res.AnalyticsEvent.Mapped.Str is populated
            case shared.AnalyticsEventMappedTypeNumber:
                // res.AnalyticsEvent.Mapped.Number is populated
            case shared.AnalyticsEventMappedTypeBoolean:
                // res.AnalyticsEvent.Mapped.Boolean is populated
            case shared.AnalyticsEventMappedTypeArrayOfAnalyticsEvent5:
                // res.AnalyticsEvent.Mapped.ArrayOfAnalyticsEvent5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.CreateAnalyticsEventRequest](../../pkg/models/operations/createanalyticseventrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.CreateAnalyticsEventResponse](../../pkg/models/operations/createanalyticseventresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreateCalendarEvent

Creates a CalendarEvent. Provide the unified CalendarEvent fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created CalendarEvent.

### Example Usage

<!-- UsageSnippet language="go" operationID="createCalendarEvent" method="post" path="/calendar/{connection_id}/event" example="calendar_event" -->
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

    res, err := s.Event.CreateCalendarEvent(ctx, operations.CreateCalendarEventRequest{
        CalendarEvent: shared.CalendarEvent{
            Attachments: []shared.CalendarAttachment{},
            Conference: []shared.CalendarConference{},
            CreatedAt: unifiedgosdk.Pointer("2019-08-04T14:33:51.814Z"),
            EndAt: unifiedgosdk.Pointer("2020-05-31T12:43:12.135Z"),
            HasConference: unifiedgosdk.Pointer(false),
            ID: unifiedgosdk.Pointer("72b13af7-79f9-4971-bb13-af0aae31b6e5"),
            IsAllDay: unifiedgosdk.Pointer(false),
            IsFree: unifiedgosdk.Pointer(false),
            IsPrivate: unifiedgosdk.Pointer(false),
            Location: unifiedgosdk.Pointer("706 Mortimer Streets"),
            Metadata: []shared.CalendarMetadata{},
            Notes: unifiedgosdk.Pointer("Ratione capillus aspernatur impedit ago."),
            Recurrence: []shared.CalendarEventRecurrence{
                shared.CalendarEventRecurrence{
                    Count: unifiedgosdk.Pointer[float64](4.0),
                    EndAt: types.MustNewTimeFromString("2025-05-14T09:30:39.725Z"),
                    ExcludedDates: []string{
                        "2024-03-14T06:37:06.958Z",
                    },
                    Frequency: shared.CalendarEventRecurrenceFrequencyYearly.ToPointer(),
                    IncludedDates: []string{
                        "2023-08-11T08:41:48.253Z",
                        "2025-03-14T04:09:38.268Z",
                        "2024-05-13T22:33:44.141Z",
                    },
                    Interval: unifiedgosdk.Pointer[float64](7.0),
                    OnDays: []shared.PropertyCalendarEventRecurrenceOnDays{
                        shared.PropertyCalendarEventRecurrenceOnDaysTu,
                        shared.PropertyCalendarEventRecurrenceOnDaysTh,
                        shared.PropertyCalendarEventRecurrenceOnDaysMo,
                        shared.PropertyCalendarEventRecurrenceOnDaysTh,
                        shared.PropertyCalendarEventRecurrenceOnDaysSa,
                        shared.PropertyCalendarEventRecurrenceOnDaysSa,
                        shared.PropertyCalendarEventRecurrenceOnDaysSa,
                    },
                    OnMonthDays: []float64{
                        -3.0,
                    },
                    OnMonths: []float64{
                        0.0,
                        1.0,
                        6.0,
                        -10.0,
                        9.0,
                        0.0,
                    },
                    OnWeeks: []float64{
                        -8.0,
                        3.0,
                        -7.0,
                        51.0,
                        -3.0,
                        -41.0,
                        15.0,
                        46.0,
                        -1.0,
                        46.0,
                        42.0,
                        11.0,
                        12.0,
                        -35.0,
                        -15.0,
                        -3.0,
                        -42.0,
                        50.0,
                        3.0,
                        -15.0,
                        -10.0,
                        6.0,
                        -53.0,
                        5.0,
                        -32.0,
                        -22.0,
                        43.0,
                        -44.0,
                        -23.0,
                        -21.0,
                        -18.0,
                        13.0,
                        -5.0,
                        2.0,
                        -49.0,
                    },
                    OnYearDays: []float64{
                        -87.0,
                        339.0,
                        341.0,
                        287.0,
                        -17.0,
                        319.0,
                        -3.0,
                        238.0,
                        -115.0,
                        -116.0,
                        283.0,
                        -61.0,
                        -254.0,
                        86.0,
                        -163.0,
                        5.0,
                        -171.0,
                        -99.0,
                        279.0,
                        19.0,
                        303.0,
                        -106.0,
                        90.0,
                        109.0,
                        -185.0,
                        -285.0,
                        -83.0,
                        -236.0,
                        66.0,
                        -215.0,
                        178.0,
                        64.0,
                        78.0,
                        5.0,
                        -251.0,
                        -79.0,
                        -271.0,
                        33.0,
                        320.0,
                        67.0,
                        -84.0,
                        -355.0,
                        -364.0,
                        348.0,
                        271.0,
                        -304.0,
                        -199.0,
                        106.0,
                        -345.0,
                        24.0,
                        -89.0,
                        -109.0,
                        -314.0,
                        365.0,
                        38.0,
                        -42.0,
                        123.0,
                        56.0,
                        -3.0,
                        31.0,
                        101.0,
                        326.0,
                        -160.0,
                        -101.0,
                        -267.0,
                        -309.0,
                        -363.0,
                        125.0,
                        -182.0,
                        363.0,
                        324.0,
                        36.0,
                        -269.0,
                        -79.0,
                        -60.0,
                        272.0,
                        -254.0,
                        -160.0,
                        -82.0,
                        19.0,
                        42.0,
                        69.0,
                        -104.0,
                        333.0,
                        236.0,
                        -287.0,
                        296.0,
                        261.0,
                        241.0,
                        348.0,
                        -72.0,
                        159.0,
                        -127.0,
                        229.0,
                        -158.0,
                        190.0,
                        -173.0,
                        -84.0,
                        -96.0,
                        176.0,
                        339.0,
                        -48.0,
                        287.0,
                        -46.0,
                        -101.0,
                        246.0,
                        -8.0,
                        -74.0,
                        338.0,
                        -51.0,
                        -42.0,
                        -128.0,
                        -169.0,
                        -174.0,
                        168.0,
                        -85.0,
                        37.0,
                        169.0,
                        -105.0,
                        231.0,
                        -250.0,
                        -286.0,
                        -7.0,
                        -121.0,
                        321.0,
                        278.0,
                        -120.0,
                        -96.0,
                        360.0,
                        337.0,
                        -258.0,
                        -179.0,
                        324.0,
                        -204.0,
                        327.0,
                        15.0,
                        365.0,
                        191.0,
                        -345.0,
                        -345.0,
                        56.0,
                        217.0,
                        60.0,
                        -264.0,
                        -248.0,
                        -316.0,
                        191.0,
                        -189.0,
                        -152.0,
                        -296.0,
                        194.0,
                        -42.0,
                        -21.0,
                        -218.0,
                        171.0,
                        -15.0,
                        301.0,
                        37.0,
                        -167.0,
                        18.0,
                        248.0,
                        -263.0,
                        27.0,
                        14.0,
                        59.0,
                        219.0,
                        -284.0,
                        221.0,
                        -76.0,
                        277.0,
                        183.0,
                        200.0,
                        -12.0,
                        -28.0,
                        -79.0,
                        150.0,
                        320.0,
                        -152.0,
                        -15.0,
                        -42.0,
                        -125.0,
                        -4.0,
                        269.0,
                        290.0,
                        52.0,
                        320.0,
                        344.0,
                        13.0,
                        -69.0,
                        255.0,
                        -154.0,
                        -281.0,
                        158.0,
                        25.0,
                        240.0,
                        -339.0,
                        96.0,
                        204.0,
                        324.0,
                        221.0,
                        37.0,
                        -333.0,
                        87.0,
                        354.0,
                        -365.0,
                        -203.0,
                        -341.0,
                        -79.0,
                        -208.0,
                        135.0,
                        132.0,
                        -351.0,
                        39.0,
                        -87.0,
                        -297.0,
                        -66.0,
                        346.0,
                        69.0,
                        -177.0,
                        235.0,
                        295.0,
                        -366.0,
                        -55.0,
                        -297.0,
                        -308.0,
                        -294.0,
                        -208.0,
                        141.0,
                        267.0,
                        64.0,
                        100.0,
                        -355.0,
                        -335.0,
                        280.0,
                        224.0,
                        259.0,
                        1.0,
                        -146.0,
                        48.0,
                        335.0,
                        363.0,
                        308.0,
                        -224.0,
                        109.0,
                        -10.0,
                        -89.0,
                        -211.0,
                        -47.0,
                        -130.0,
                        341.0,
                        -250.0,
                        295.0,
                        -329.0,
                        -205.0,
                        231.0,
                        247.0,
                        -228.0,
                        166.0,
                        -28.0,
                        36.0,
                        277.0,
                        -115.0,
                        100.0,
                        2.0,
                        81.0,
                        -66.0,
                        31.0,
                        -39.0,
                        -319.0,
                        -251.0,
                        -254.0,
                    },
                    Timezone: unifiedgosdk.Pointer("Pacific/Marquesas"),
                    WeekStart: shared.WeekStartTu.ToPointer(),
                },
            },
            StartAt: unifiedgosdk.Pointer("2020-05-31T03:15:56.309Z"),
            Status: shared.CalendarEventStatusConfirmed.ToPointer(),
            Subject: unifiedgosdk.Pointer("Bestia vigor credo coadunatio appello error centum aegre."),
            Timezone: unifiedgosdk.Pointer("Europe/Moscow"),
            UpdatedAt: unifiedgosdk.Pointer("2020-07-08T08:56:25.975Z"),
            WebURL: unifiedgosdk.Pointer("https://good-natured-numeracy.net"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CalendarEvent != nil {
        switch res.CalendarEvent.Mapped.Type {
            case shared.CalendarEventMappedTypeMapOfAny:
                // res.CalendarEvent.Mapped.MapOfAny is populated
            case shared.CalendarEventMappedTypeStr:
                // res.CalendarEvent.Mapped.Str is populated
            case shared.CalendarEventMappedTypeNumber:
                // res.CalendarEvent.Mapped.Number is populated
            case shared.CalendarEventMappedTypeBoolean:
                // res.CalendarEvent.Mapped.Boolean is populated
            case shared.CalendarEventMappedTypeArrayOfCalendarEvent5:
                // res.CalendarEvent.Mapped.ArrayOfCalendarEvent5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.CreateCalendarEventRequest](../../pkg/models/operations/createcalendareventrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.CreateCalendarEventResponse](../../pkg/models/operations/createcalendareventresponse.md), error**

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

    res, err := s.Event.CreateCdpEvent(ctx, operations.CreateCdpEventRequest{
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

## CreateCrmEvent

Creates a CrmEvent. Provide the unified CrmEvent fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created CrmEvent.

### Example Usage

<!-- UsageSnippet language="go" operationID="createCrmEvent" method="post" path="/crm/{connection_id}/event" example="crm_event" -->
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

    res, err := s.Event.CreateCrmEvent(ctx, operations.CreateCrmEventRequest{
        CrmEvent: shared.CrmEvent{
            Call: &shared.PropertyCrmEventCall{
                Description: unifiedgosdk.Pointer("Accusantium attero deludo."),
                Duration: unifiedgosdk.Pointer[float64](64.0),
                StartAt: types.MustNewTimeFromString("2025-01-25T16:54:47.860Z"),
            },
            CreatedAt: types.MustNewTimeFromString("2020-07-14T04:53:23.784Z"),
            ID: unifiedgosdk.Pointer("9d64d41b-4512-4acc-9b2d-636ab7f6dcd8"),
            Metadata: []shared.CrmMetadata{},
            Type: shared.CrmEventTypeCall.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-12-15T04:36:32.723Z"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CrmEvent != nil {
        switch res.CrmEvent.Mapped.Type {
            case shared.CrmEventMappedTypeMapOfAny:
                // res.CrmEvent.Mapped.MapOfAny is populated
            case shared.CrmEventMappedTypeStr:
                // res.CrmEvent.Mapped.Str is populated
            case shared.CrmEventMappedTypeNumber:
                // res.CrmEvent.Mapped.Number is populated
            case shared.CrmEventMappedTypeBoolean:
                // res.CrmEvent.Mapped.Boolean is populated
            case shared.CrmEventMappedTypeArrayOfCrmEvent5:
                // res.CrmEvent.Mapped.ArrayOfCrmEvent5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.CreateCrmEventRequest](../../pkg/models/operations/createcrmeventrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.CreateCrmEventResponse](../../pkg/models/operations/createcrmeventresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetAnalyticsEvent

Retrieves a single AnalyticsEvent by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getAnalyticsEvent" method="get" path="/analytics/{connection_id}/event/{id}" -->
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

    res, err := s.Event.GetAnalyticsEvent(ctx, operations.GetAnalyticsEventRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AnalyticsEvent != nil {
        switch res.AnalyticsEvent.Mapped.Type {
            case shared.AnalyticsEventMappedTypeMapOfAny:
                // res.AnalyticsEvent.Mapped.MapOfAny is populated
            case shared.AnalyticsEventMappedTypeStr:
                // res.AnalyticsEvent.Mapped.Str is populated
            case shared.AnalyticsEventMappedTypeNumber:
                // res.AnalyticsEvent.Mapped.Number is populated
            case shared.AnalyticsEventMappedTypeBoolean:
                // res.AnalyticsEvent.Mapped.Boolean is populated
            case shared.AnalyticsEventMappedTypeArrayOfAnalyticsEvent5:
                // res.AnalyticsEvent.Mapped.ArrayOfAnalyticsEvent5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.GetAnalyticsEventRequest](../../pkg/models/operations/getanalyticseventrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.GetAnalyticsEventResponse](../../pkg/models/operations/getanalyticseventresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetCalendarEvent

Retrieves a single CalendarEvent by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getCalendarEvent" method="get" path="/calendar/{connection_id}/event/{id}" -->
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

    res, err := s.Event.GetCalendarEvent(ctx, operations.GetCalendarEventRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CalendarEvent != nil {
        switch res.CalendarEvent.Mapped.Type {
            case shared.CalendarEventMappedTypeMapOfAny:
                // res.CalendarEvent.Mapped.MapOfAny is populated
            case shared.CalendarEventMappedTypeStr:
                // res.CalendarEvent.Mapped.Str is populated
            case shared.CalendarEventMappedTypeNumber:
                // res.CalendarEvent.Mapped.Number is populated
            case shared.CalendarEventMappedTypeBoolean:
                // res.CalendarEvent.Mapped.Boolean is populated
            case shared.CalendarEventMappedTypeArrayOfCalendarEvent5:
                // res.CalendarEvent.Mapped.ArrayOfCalendarEvent5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.GetCalendarEventRequest](../../pkg/models/operations/getcalendareventrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.GetCalendarEventResponse](../../pkg/models/operations/getcalendareventresponse.md), error**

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

    res, err := s.Event.GetCdpEvent(ctx, operations.GetCdpEventRequest{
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

## GetClubsEvent

Retrieves a single ClubsEvent by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getClubsEvent" method="get" path="/clubs/{connection_id}/event/{id}" -->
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

    res, err := s.Event.GetClubsEvent(ctx, operations.GetClubsEventRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ClubsEvent != nil {
        switch res.ClubsEvent.Mapped.Type {
            case shared.ClubsEventMappedTypeMapOfAny:
                // res.ClubsEvent.Mapped.MapOfAny is populated
            case shared.ClubsEventMappedTypeStr:
                // res.ClubsEvent.Mapped.Str is populated
            case shared.ClubsEventMappedTypeNumber:
                // res.ClubsEvent.Mapped.Number is populated
            case shared.ClubsEventMappedTypeBoolean:
                // res.ClubsEvent.Mapped.Boolean is populated
            case shared.ClubsEventMappedTypeArrayOfClubsEvent5:
                // res.ClubsEvent.Mapped.ArrayOfClubsEvent5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `ctx`                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                  | :heavy_check_mark:                                                                     | The context to use for the request.                                                    |
| `request`                                                                              | [operations.GetClubsEventRequest](../../pkg/models/operations/getclubseventrequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `opts`                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                           | :heavy_minus_sign:                                                                     | The options for this request.                                                          |

### Response

**[*operations.GetClubsEventResponse](../../pkg/models/operations/getclubseventresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetCrmEvent

Retrieves a single CrmEvent by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getCrmEvent" method="get" path="/crm/{connection_id}/event/{id}" -->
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

    res, err := s.Event.GetCrmEvent(ctx, operations.GetCrmEventRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CrmEvent != nil {
        switch res.CrmEvent.Mapped.Type {
            case shared.CrmEventMappedTypeMapOfAny:
                // res.CrmEvent.Mapped.MapOfAny is populated
            case shared.CrmEventMappedTypeStr:
                // res.CrmEvent.Mapped.Str is populated
            case shared.CrmEventMappedTypeNumber:
                // res.CrmEvent.Mapped.Number is populated
            case shared.CrmEventMappedTypeBoolean:
                // res.CrmEvent.Mapped.Boolean is populated
            case shared.CrmEventMappedTypeArrayOfCrmEvent5:
                // res.CrmEvent.Mapped.ArrayOfCrmEvent5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `ctx`                                                                              | [context.Context](https://pkg.go.dev/context#Context)                              | :heavy_check_mark:                                                                 | The context to use for the request.                                                |
| `request`                                                                          | [operations.GetCrmEventRequest](../../pkg/models/operations/getcrmeventrequest.md) | :heavy_check_mark:                                                                 | The request object to use for the request.                                         |
| `opts`                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                       | :heavy_minus_sign:                                                                 | The options for this request.                                                      |

### Response

**[*operations.GetCrmEventResponse](../../pkg/models/operations/getcrmeventresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListAnalyticsEvents

Returns a list of AnalyticsEvents. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listAnalyticsEvents" method="get" path="/analytics/{connection_id}/event" -->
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

    res, err := s.Event.ListAnalyticsEvents(ctx, operations.ListAnalyticsEventsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.AnalyticsEvents != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.ListAnalyticsEventsRequest](../../pkg/models/operations/listanalyticseventsrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.ListAnalyticsEventsResponse](../../pkg/models/operations/listanalyticseventsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListCalendarEvents

Returns a list of CalendarEvents. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listCalendarEvents" method="get" path="/calendar/{connection_id}/event" -->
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

    res, err := s.Event.ListCalendarEvents(ctx, operations.ListCalendarEventsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CalendarEvents != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.ListCalendarEventsRequest](../../pkg/models/operations/listcalendareventsrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.ListCalendarEventsResponse](../../pkg/models/operations/listcalendareventsresponse.md), error**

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

    res, err := s.Event.ListCdpEvents(ctx, operations.ListCdpEventsRequest{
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

## ListClubsEvents

Returns a list of ClubsEvents. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listClubsEvents" method="get" path="/clubs/{connection_id}/event" -->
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

    res, err := s.Event.ListClubsEvents(ctx, operations.ListClubsEventsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ClubsEvents != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.ListClubsEventsRequest](../../pkg/models/operations/listclubseventsrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.ListClubsEventsResponse](../../pkg/models/operations/listclubseventsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListCrmEvents

Returns a list of CrmEvents. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listCrmEvents" method="get" path="/crm/{connection_id}/event" -->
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

    res, err := s.Event.ListCrmEvents(ctx, operations.ListCrmEventsRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CrmEvents != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `ctx`                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                  | :heavy_check_mark:                                                                     | The context to use for the request.                                                    |
| `request`                                                                              | [operations.ListCrmEventsRequest](../../pkg/models/operations/listcrmeventsrequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `opts`                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                           | :heavy_minus_sign:                                                                     | The options for this request.                                                          |

### Response

**[*operations.ListCrmEventsResponse](../../pkg/models/operations/listcrmeventsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchCalendarEvent

Updates the CalendarEvent identified by `id`. Provide the unified CalendarEvent fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchCalendarEvent" method="patch" path="/calendar/{connection_id}/event/{id}" example="calendar_event" -->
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

    res, err := s.Event.PatchCalendarEvent(ctx, operations.PatchCalendarEventRequest{
        CalendarEvent: shared.CalendarEvent{
            Attachments: []shared.CalendarAttachment{},
            Conference: []shared.CalendarConference{},
            CreatedAt: unifiedgosdk.Pointer("2019-08-04T14:33:51.814Z"),
            EndAt: unifiedgosdk.Pointer("2020-05-31T12:43:12.137Z"),
            HasConference: unifiedgosdk.Pointer(false),
            ID: unifiedgosdk.Pointer("c5bdea2a-e2b2-424a-b097-9faa04c2d6f6"),
            IsAllDay: unifiedgosdk.Pointer(false),
            IsFree: unifiedgosdk.Pointer(false),
            IsPrivate: unifiedgosdk.Pointer(false),
            Location: unifiedgosdk.Pointer("706 Mortimer Streets"),
            Metadata: []shared.CalendarMetadata{},
            Notes: unifiedgosdk.Pointer("Ratione capillus aspernatur impedit ago."),
            Recurrence: []shared.CalendarEventRecurrence{
                shared.CalendarEventRecurrence{
                    Count: unifiedgosdk.Pointer[float64](4.0),
                    EndAt: types.MustNewTimeFromString("2025-05-14T09:30:39.736Z"),
                    ExcludedDates: []string{
                        "2024-03-14T06:37:06.967Z",
                    },
                    Frequency: shared.CalendarEventRecurrenceFrequencyYearly.ToPointer(),
                    IncludedDates: []string{
                        "2023-08-11T08:41:48.262Z",
                        "2025-03-14T04:09:38.279Z",
                        "2024-05-13T22:33:44.150Z",
                    },
                    Interval: unifiedgosdk.Pointer[float64](7.0),
                    OnDays: []shared.PropertyCalendarEventRecurrenceOnDays{
                        shared.PropertyCalendarEventRecurrenceOnDaysTu,
                        shared.PropertyCalendarEventRecurrenceOnDaysTh,
                        shared.PropertyCalendarEventRecurrenceOnDaysMo,
                        shared.PropertyCalendarEventRecurrenceOnDaysTh,
                        shared.PropertyCalendarEventRecurrenceOnDaysSa,
                        shared.PropertyCalendarEventRecurrenceOnDaysSa,
                        shared.PropertyCalendarEventRecurrenceOnDaysSa,
                    },
                    OnMonthDays: []float64{
                        -3.0,
                    },
                    OnMonths: []float64{
                        0.0,
                        1.0,
                        6.0,
                        -10.0,
                        9.0,
                        0.0,
                    },
                    OnWeeks: []float64{
                        -8.0,
                        3.0,
                        -7.0,
                        51.0,
                        -3.0,
                        -41.0,
                        15.0,
                        46.0,
                        -1.0,
                        46.0,
                        42.0,
                        11.0,
                        12.0,
                        -35.0,
                        -15.0,
                        -3.0,
                        -42.0,
                        50.0,
                        3.0,
                        -15.0,
                        -10.0,
                        6.0,
                        -53.0,
                        5.0,
                        -32.0,
                        -22.0,
                        43.0,
                        -44.0,
                        -23.0,
                        -21.0,
                        -18.0,
                        13.0,
                        -5.0,
                        2.0,
                        -49.0,
                    },
                    OnYearDays: []float64{
                        -87.0,
                        339.0,
                        341.0,
                        287.0,
                        -17.0,
                        319.0,
                        -3.0,
                        238.0,
                        -115.0,
                        -116.0,
                        283.0,
                        -61.0,
                        -254.0,
                        86.0,
                        -163.0,
                        5.0,
                        -171.0,
                        -99.0,
                        279.0,
                        19.0,
                        303.0,
                        -106.0,
                        90.0,
                        109.0,
                        -185.0,
                        -285.0,
                        -83.0,
                        -236.0,
                        66.0,
                        -215.0,
                        178.0,
                        64.0,
                        78.0,
                        5.0,
                        -251.0,
                        -79.0,
                        -271.0,
                        33.0,
                        320.0,
                        67.0,
                        -84.0,
                        -355.0,
                        -364.0,
                        348.0,
                        271.0,
                        -304.0,
                        -199.0,
                        106.0,
                        -345.0,
                        24.0,
                        -89.0,
                        -109.0,
                        -314.0,
                        365.0,
                        38.0,
                        -42.0,
                        123.0,
                        56.0,
                        -3.0,
                        31.0,
                        101.0,
                        326.0,
                        -160.0,
                        -101.0,
                        -267.0,
                        -309.0,
                        -363.0,
                        125.0,
                        -182.0,
                        363.0,
                        324.0,
                        36.0,
                        -269.0,
                        -79.0,
                        -60.0,
                        272.0,
                        -254.0,
                        -160.0,
                        -82.0,
                        19.0,
                        42.0,
                        69.0,
                        -104.0,
                        333.0,
                        236.0,
                        -287.0,
                        296.0,
                        261.0,
                        241.0,
                        348.0,
                        -72.0,
                        159.0,
                        -127.0,
                        229.0,
                        -158.0,
                        190.0,
                        -173.0,
                        -84.0,
                        -96.0,
                        176.0,
                        339.0,
                        -48.0,
                        287.0,
                        -46.0,
                        -101.0,
                        246.0,
                        -8.0,
                        -74.0,
                        338.0,
                        -51.0,
                        -42.0,
                        -128.0,
                        -169.0,
                        -174.0,
                        168.0,
                        -85.0,
                        37.0,
                        169.0,
                        -105.0,
                        231.0,
                        -250.0,
                        -286.0,
                        -7.0,
                        -121.0,
                        321.0,
                        278.0,
                        -120.0,
                        -96.0,
                        360.0,
                        337.0,
                        -258.0,
                        -179.0,
                        324.0,
                        -204.0,
                        327.0,
                        15.0,
                        365.0,
                        191.0,
                        -345.0,
                        -345.0,
                        56.0,
                        217.0,
                        60.0,
                        -264.0,
                        -248.0,
                        -316.0,
                        191.0,
                        -189.0,
                        -152.0,
                        -296.0,
                        194.0,
                        -42.0,
                        -21.0,
                        -218.0,
                        171.0,
                        -15.0,
                        301.0,
                        37.0,
                        -167.0,
                        18.0,
                        248.0,
                        -263.0,
                        27.0,
                        14.0,
                        59.0,
                        219.0,
                        -284.0,
                        221.0,
                        -76.0,
                        277.0,
                        183.0,
                        200.0,
                        -12.0,
                        -28.0,
                        -79.0,
                        150.0,
                        320.0,
                        -152.0,
                        -15.0,
                        -42.0,
                        -125.0,
                        -4.0,
                        269.0,
                        290.0,
                        52.0,
                        320.0,
                        344.0,
                        13.0,
                        -69.0,
                        255.0,
                        -154.0,
                        -281.0,
                        158.0,
                        25.0,
                        240.0,
                        -339.0,
                        96.0,
                        204.0,
                        324.0,
                        221.0,
                        37.0,
                        -333.0,
                        87.0,
                        354.0,
                        -365.0,
                        -203.0,
                        -341.0,
                        -79.0,
                        -208.0,
                        135.0,
                        132.0,
                        -351.0,
                        39.0,
                        -87.0,
                        -297.0,
                        -66.0,
                        346.0,
                        69.0,
                        -177.0,
                        235.0,
                        295.0,
                        -366.0,
                        -55.0,
                        -297.0,
                        -308.0,
                        -294.0,
                        -208.0,
                        141.0,
                        267.0,
                        64.0,
                        100.0,
                        -355.0,
                        -335.0,
                        280.0,
                        224.0,
                        259.0,
                        1.0,
                        -146.0,
                        48.0,
                        335.0,
                        363.0,
                        308.0,
                        -224.0,
                        109.0,
                        -10.0,
                        -89.0,
                        -211.0,
                        -47.0,
                        -130.0,
                        341.0,
                        -250.0,
                        295.0,
                        -329.0,
                        -205.0,
                        231.0,
                        247.0,
                        -228.0,
                        166.0,
                        -28.0,
                        36.0,
                        277.0,
                        -115.0,
                        100.0,
                        2.0,
                        81.0,
                        -66.0,
                        31.0,
                        -39.0,
                        -319.0,
                        -251.0,
                        -254.0,
                    },
                    Timezone: unifiedgosdk.Pointer("Pacific/Marquesas"),
                    WeekStart: shared.WeekStartTu.ToPointer(),
                },
            },
            StartAt: unifiedgosdk.Pointer("2020-05-31T03:15:56.310Z"),
            Status: shared.CalendarEventStatusConfirmed.ToPointer(),
            Subject: unifiedgosdk.Pointer("Bestia vigor credo coadunatio appello error centum aegre."),
            Timezone: unifiedgosdk.Pointer("Europe/Moscow"),
            UpdatedAt: unifiedgosdk.Pointer("2020-07-08T08:56:25.977Z"),
            WebURL: unifiedgosdk.Pointer("https://good-natured-numeracy.net"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CalendarEvent != nil {
        switch res.CalendarEvent.Mapped.Type {
            case shared.CalendarEventMappedTypeMapOfAny:
                // res.CalendarEvent.Mapped.MapOfAny is populated
            case shared.CalendarEventMappedTypeStr:
                // res.CalendarEvent.Mapped.Str is populated
            case shared.CalendarEventMappedTypeNumber:
                // res.CalendarEvent.Mapped.Number is populated
            case shared.CalendarEventMappedTypeBoolean:
                // res.CalendarEvent.Mapped.Boolean is populated
            case shared.CalendarEventMappedTypeArrayOfCalendarEvent5:
                // res.CalendarEvent.Mapped.ArrayOfCalendarEvent5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.PatchCalendarEventRequest](../../pkg/models/operations/patchcalendareventrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.PatchCalendarEventResponse](../../pkg/models/operations/patchcalendareventresponse.md), error**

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

    res, err := s.Event.PatchCdpEvent(ctx, operations.PatchCdpEventRequest{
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

## PatchCrmEvent

Updates the CrmEvent identified by `id`. Provide the unified CrmEvent fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchCrmEvent" method="patch" path="/crm/{connection_id}/event/{id}" example="crm_event" -->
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

    res, err := s.Event.PatchCrmEvent(ctx, operations.PatchCrmEventRequest{
        CrmEvent: shared.CrmEvent{
            Call: &shared.PropertyCrmEventCall{
                Description: unifiedgosdk.Pointer("Accusantium attero deludo."),
                Duration: unifiedgosdk.Pointer[float64](64.0),
                StartAt: types.MustNewTimeFromString("2025-01-25T16:54:47.873Z"),
            },
            CreatedAt: types.MustNewTimeFromString("2020-07-14T04:53:23.784Z"),
            ID: unifiedgosdk.Pointer("d0116b9e-7851-435c-a704-6c9a2809a7b3"),
            Metadata: []shared.CrmMetadata{},
            Type: shared.CrmEventTypeCall.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-12-15T04:36:32.742Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CrmEvent != nil {
        switch res.CrmEvent.Mapped.Type {
            case shared.CrmEventMappedTypeMapOfAny:
                // res.CrmEvent.Mapped.MapOfAny is populated
            case shared.CrmEventMappedTypeStr:
                // res.CrmEvent.Mapped.Str is populated
            case shared.CrmEventMappedTypeNumber:
                // res.CrmEvent.Mapped.Number is populated
            case shared.CrmEventMappedTypeBoolean:
                // res.CrmEvent.Mapped.Boolean is populated
            case shared.CrmEventMappedTypeArrayOfCrmEvent5:
                // res.CrmEvent.Mapped.ArrayOfCrmEvent5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `ctx`                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                  | :heavy_check_mark:                                                                     | The context to use for the request.                                                    |
| `request`                                                                              | [operations.PatchCrmEventRequest](../../pkg/models/operations/patchcrmeventrequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `opts`                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                           | :heavy_minus_sign:                                                                     | The options for this request.                                                          |

### Response

**[*operations.PatchCrmEventResponse](../../pkg/models/operations/patchcrmeventresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchMessagingEvent

Updates the MessagingEvent identified by `id`. Provide the unified MessagingEvent fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchMessagingEvent" method="patch" path="/messaging/{connection_id}/event/{id}" example="messaging_event" -->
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

    res, err := s.Event.PatchMessagingEvent(ctx, operations.PatchMessagingEventRequest{
        MessagingEvent: shared.MessagingEvent{
            Channel: &shared.PropertyMessagingEventChannel{
                ID: unifiedgosdk.Pointer(""),
                Name: unifiedgosdk.Pointer(""),
            },
            CreatedAt: types.MustNewTimeFromString("2019-05-30T19:44:46.461Z"),
            ID: unifiedgosdk.Pointer("8423abd6-27fc-4f31-9bda-1e4c3f775f56"),
            IsReplacingOriginal: unifiedgosdk.Pointer(false),
            Metadata: []shared.MessagingMetadata{},
            Type: shared.MessagingEventTypeButtonClick.ToPointer(),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.MessagingEvent != nil {
        switch res.MessagingEvent.Mapped.Type {
            case shared.MessagingEventMappedTypeMapOfAny:
                // res.MessagingEvent.Mapped.MapOfAny is populated
            case shared.MessagingEventMappedTypeStr:
                // res.MessagingEvent.Mapped.Str is populated
            case shared.MessagingEventMappedTypeNumber:
                // res.MessagingEvent.Mapped.Number is populated
            case shared.MessagingEventMappedTypeBoolean:
                // res.MessagingEvent.Mapped.Boolean is populated
            case shared.MessagingEventMappedTypeArrayOfMessagingEvent5:
                // res.MessagingEvent.Mapped.ArrayOfMessagingEvent5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.PatchMessagingEventRequest](../../pkg/models/operations/patchmessagingeventrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.PatchMessagingEventResponse](../../pkg/models/operations/patchmessagingeventresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveCalendarEvent

Deletes the CalendarEvent identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeCalendarEvent" method="delete" path="/calendar/{connection_id}/event/{id}" -->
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

    res, err := s.Event.RemoveCalendarEvent(ctx, operations.RemoveCalendarEventRequest{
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
| `request`                                                                                          | [operations.RemoveCalendarEventRequest](../../pkg/models/operations/removecalendareventrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.RemoveCalendarEventResponse](../../pkg/models/operations/removecalendareventresponse.md), error**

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

    res, err := s.Event.RemoveCdpEvent(ctx, operations.RemoveCdpEventRequest{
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

## RemoveCrmEvent

Deletes the CrmEvent identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeCrmEvent" method="delete" path="/crm/{connection_id}/event/{id}" -->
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

    res, err := s.Event.RemoveCrmEvent(ctx, operations.RemoveCrmEventRequest{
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
| `request`                                                                                | [operations.RemoveCrmEventRequest](../../pkg/models/operations/removecrmeventrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.RemoveCrmEventResponse](../../pkg/models/operations/removecrmeventresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateCalendarEvent

Updates the CalendarEvent identified by `id`. Provide the unified CalendarEvent fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateCalendarEvent" method="put" path="/calendar/{connection_id}/event/{id}" example="calendar_event" -->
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

    res, err := s.Event.UpdateCalendarEvent(ctx, operations.UpdateCalendarEventRequest{
        CalendarEvent: shared.CalendarEvent{
            Attachments: []shared.CalendarAttachment{},
            Conference: []shared.CalendarConference{},
            CreatedAt: unifiedgosdk.Pointer("2019-08-04T14:33:51.814Z"),
            EndAt: unifiedgosdk.Pointer("2020-05-31T12:43:12.137Z"),
            HasConference: unifiedgosdk.Pointer(false),
            ID: unifiedgosdk.Pointer("c5bdea2a-e2b2-424a-b097-9faa04c2d6f6"),
            IsAllDay: unifiedgosdk.Pointer(false),
            IsFree: unifiedgosdk.Pointer(false),
            IsPrivate: unifiedgosdk.Pointer(false),
            Location: unifiedgosdk.Pointer("706 Mortimer Streets"),
            Metadata: []shared.CalendarMetadata{},
            Notes: unifiedgosdk.Pointer("Ratione capillus aspernatur impedit ago."),
            Recurrence: []shared.CalendarEventRecurrence{
                shared.CalendarEventRecurrence{
                    Count: unifiedgosdk.Pointer[float64](4.0),
                    EndAt: types.MustNewTimeFromString("2025-05-14T09:30:39.736Z"),
                    ExcludedDates: []string{
                        "2024-03-14T06:37:06.967Z",
                    },
                    Frequency: shared.CalendarEventRecurrenceFrequencyYearly.ToPointer(),
                    IncludedDates: []string{
                        "2023-08-11T08:41:48.262Z",
                        "2025-03-14T04:09:38.279Z",
                        "2024-05-13T22:33:44.150Z",
                    },
                    Interval: unifiedgosdk.Pointer[float64](7.0),
                    OnDays: []shared.PropertyCalendarEventRecurrenceOnDays{
                        shared.PropertyCalendarEventRecurrenceOnDaysTu,
                        shared.PropertyCalendarEventRecurrenceOnDaysTh,
                        shared.PropertyCalendarEventRecurrenceOnDaysMo,
                        shared.PropertyCalendarEventRecurrenceOnDaysTh,
                        shared.PropertyCalendarEventRecurrenceOnDaysSa,
                        shared.PropertyCalendarEventRecurrenceOnDaysSa,
                        shared.PropertyCalendarEventRecurrenceOnDaysSa,
                    },
                    OnMonthDays: []float64{
                        -3.0,
                    },
                    OnMonths: []float64{
                        0.0,
                        1.0,
                        6.0,
                        -10.0,
                        9.0,
                        0.0,
                    },
                    OnWeeks: []float64{
                        -8.0,
                        3.0,
                        -7.0,
                        51.0,
                        -3.0,
                        -41.0,
                        15.0,
                        46.0,
                        -1.0,
                        46.0,
                        42.0,
                        11.0,
                        12.0,
                        -35.0,
                        -15.0,
                        -3.0,
                        -42.0,
                        50.0,
                        3.0,
                        -15.0,
                        -10.0,
                        6.0,
                        -53.0,
                        5.0,
                        -32.0,
                        -22.0,
                        43.0,
                        -44.0,
                        -23.0,
                        -21.0,
                        -18.0,
                        13.0,
                        -5.0,
                        2.0,
                        -49.0,
                    },
                    OnYearDays: []float64{
                        -87.0,
                        339.0,
                        341.0,
                        287.0,
                        -17.0,
                        319.0,
                        -3.0,
                        238.0,
                        -115.0,
                        -116.0,
                        283.0,
                        -61.0,
                        -254.0,
                        86.0,
                        -163.0,
                        5.0,
                        -171.0,
                        -99.0,
                        279.0,
                        19.0,
                        303.0,
                        -106.0,
                        90.0,
                        109.0,
                        -185.0,
                        -285.0,
                        -83.0,
                        -236.0,
                        66.0,
                        -215.0,
                        178.0,
                        64.0,
                        78.0,
                        5.0,
                        -251.0,
                        -79.0,
                        -271.0,
                        33.0,
                        320.0,
                        67.0,
                        -84.0,
                        -355.0,
                        -364.0,
                        348.0,
                        271.0,
                        -304.0,
                        -199.0,
                        106.0,
                        -345.0,
                        24.0,
                        -89.0,
                        -109.0,
                        -314.0,
                        365.0,
                        38.0,
                        -42.0,
                        123.0,
                        56.0,
                        -3.0,
                        31.0,
                        101.0,
                        326.0,
                        -160.0,
                        -101.0,
                        -267.0,
                        -309.0,
                        -363.0,
                        125.0,
                        -182.0,
                        363.0,
                        324.0,
                        36.0,
                        -269.0,
                        -79.0,
                        -60.0,
                        272.0,
                        -254.0,
                        -160.0,
                        -82.0,
                        19.0,
                        42.0,
                        69.0,
                        -104.0,
                        333.0,
                        236.0,
                        -287.0,
                        296.0,
                        261.0,
                        241.0,
                        348.0,
                        -72.0,
                        159.0,
                        -127.0,
                        229.0,
                        -158.0,
                        190.0,
                        -173.0,
                        -84.0,
                        -96.0,
                        176.0,
                        339.0,
                        -48.0,
                        287.0,
                        -46.0,
                        -101.0,
                        246.0,
                        -8.0,
                        -74.0,
                        338.0,
                        -51.0,
                        -42.0,
                        -128.0,
                        -169.0,
                        -174.0,
                        168.0,
                        -85.0,
                        37.0,
                        169.0,
                        -105.0,
                        231.0,
                        -250.0,
                        -286.0,
                        -7.0,
                        -121.0,
                        321.0,
                        278.0,
                        -120.0,
                        -96.0,
                        360.0,
                        337.0,
                        -258.0,
                        -179.0,
                        324.0,
                        -204.0,
                        327.0,
                        15.0,
                        365.0,
                        191.0,
                        -345.0,
                        -345.0,
                        56.0,
                        217.0,
                        60.0,
                        -264.0,
                        -248.0,
                        -316.0,
                        191.0,
                        -189.0,
                        -152.0,
                        -296.0,
                        194.0,
                        -42.0,
                        -21.0,
                        -218.0,
                        171.0,
                        -15.0,
                        301.0,
                        37.0,
                        -167.0,
                        18.0,
                        248.0,
                        -263.0,
                        27.0,
                        14.0,
                        59.0,
                        219.0,
                        -284.0,
                        221.0,
                        -76.0,
                        277.0,
                        183.0,
                        200.0,
                        -12.0,
                        -28.0,
                        -79.0,
                        150.0,
                        320.0,
                        -152.0,
                        -15.0,
                        -42.0,
                        -125.0,
                        -4.0,
                        269.0,
                        290.0,
                        52.0,
                        320.0,
                        344.0,
                        13.0,
                        -69.0,
                        255.0,
                        -154.0,
                        -281.0,
                        158.0,
                        25.0,
                        240.0,
                        -339.0,
                        96.0,
                        204.0,
                        324.0,
                        221.0,
                        37.0,
                        -333.0,
                        87.0,
                        354.0,
                        -365.0,
                        -203.0,
                        -341.0,
                        -79.0,
                        -208.0,
                        135.0,
                        132.0,
                        -351.0,
                        39.0,
                        -87.0,
                        -297.0,
                        -66.0,
                        346.0,
                        69.0,
                        -177.0,
                        235.0,
                        295.0,
                        -366.0,
                        -55.0,
                        -297.0,
                        -308.0,
                        -294.0,
                        -208.0,
                        141.0,
                        267.0,
                        64.0,
                        100.0,
                        -355.0,
                        -335.0,
                        280.0,
                        224.0,
                        259.0,
                        1.0,
                        -146.0,
                        48.0,
                        335.0,
                        363.0,
                        308.0,
                        -224.0,
                        109.0,
                        -10.0,
                        -89.0,
                        -211.0,
                        -47.0,
                        -130.0,
                        341.0,
                        -250.0,
                        295.0,
                        -329.0,
                        -205.0,
                        231.0,
                        247.0,
                        -228.0,
                        166.0,
                        -28.0,
                        36.0,
                        277.0,
                        -115.0,
                        100.0,
                        2.0,
                        81.0,
                        -66.0,
                        31.0,
                        -39.0,
                        -319.0,
                        -251.0,
                        -254.0,
                    },
                    Timezone: unifiedgosdk.Pointer("Pacific/Marquesas"),
                    WeekStart: shared.WeekStartTu.ToPointer(),
                },
            },
            StartAt: unifiedgosdk.Pointer("2020-05-31T03:15:56.310Z"),
            Status: shared.CalendarEventStatusConfirmed.ToPointer(),
            Subject: unifiedgosdk.Pointer("Bestia vigor credo coadunatio appello error centum aegre."),
            Timezone: unifiedgosdk.Pointer("Europe/Moscow"),
            UpdatedAt: unifiedgosdk.Pointer("2020-07-08T08:56:25.977Z"),
            WebURL: unifiedgosdk.Pointer("https://good-natured-numeracy.net"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CalendarEvent != nil {
        switch res.CalendarEvent.Mapped.Type {
            case shared.CalendarEventMappedTypeMapOfAny:
                // res.CalendarEvent.Mapped.MapOfAny is populated
            case shared.CalendarEventMappedTypeStr:
                // res.CalendarEvent.Mapped.Str is populated
            case shared.CalendarEventMappedTypeNumber:
                // res.CalendarEvent.Mapped.Number is populated
            case shared.CalendarEventMappedTypeBoolean:
                // res.CalendarEvent.Mapped.Boolean is populated
            case shared.CalendarEventMappedTypeArrayOfCalendarEvent5:
                // res.CalendarEvent.Mapped.ArrayOfCalendarEvent5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.UpdateCalendarEventRequest](../../pkg/models/operations/updatecalendareventrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.UpdateCalendarEventResponse](../../pkg/models/operations/updatecalendareventresponse.md), error**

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

    res, err := s.Event.UpdateCdpEvent(ctx, operations.UpdateCdpEventRequest{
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

## UpdateCrmEvent

Updates the CrmEvent identified by `id`. Provide the unified CrmEvent fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateCrmEvent" method="put" path="/crm/{connection_id}/event/{id}" example="crm_event" -->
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

    res, err := s.Event.UpdateCrmEvent(ctx, operations.UpdateCrmEventRequest{
        CrmEvent: shared.CrmEvent{
            Call: &shared.PropertyCrmEventCall{
                Description: unifiedgosdk.Pointer("Accusantium attero deludo."),
                Duration: unifiedgosdk.Pointer[float64](64.0),
                StartAt: types.MustNewTimeFromString("2025-01-25T16:54:47.873Z"),
            },
            CreatedAt: types.MustNewTimeFromString("2020-07-14T04:53:23.784Z"),
            ID: unifiedgosdk.Pointer("d0116b9e-7851-435c-a704-6c9a2809a7b3"),
            Metadata: []shared.CrmMetadata{},
            Type: shared.CrmEventTypeCall.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2026-12-15T04:36:32.742Z"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CrmEvent != nil {
        switch res.CrmEvent.Mapped.Type {
            case shared.CrmEventMappedTypeMapOfAny:
                // res.CrmEvent.Mapped.MapOfAny is populated
            case shared.CrmEventMappedTypeStr:
                // res.CrmEvent.Mapped.Str is populated
            case shared.CrmEventMappedTypeNumber:
                // res.CrmEvent.Mapped.Number is populated
            case shared.CrmEventMappedTypeBoolean:
                // res.CrmEvent.Mapped.Boolean is populated
            case shared.CrmEventMappedTypeArrayOfCrmEvent5:
                // res.CrmEvent.Mapped.ArrayOfCrmEvent5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.UpdateCrmEventRequest](../../pkg/models/operations/updatecrmeventrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.UpdateCrmEventResponse](../../pkg/models/operations/updatecrmeventresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateMessagingEvent

Updates the MessagingEvent identified by `id`. Provide the unified MessagingEvent fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateMessagingEvent" method="put" path="/messaging/{connection_id}/event/{id}" example="messaging_event" -->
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

    res, err := s.Event.UpdateMessagingEvent(ctx, operations.UpdateMessagingEventRequest{
        MessagingEvent: shared.MessagingEvent{
            Channel: &shared.PropertyMessagingEventChannel{
                ID: unifiedgosdk.Pointer(""),
                Name: unifiedgosdk.Pointer(""),
            },
            CreatedAt: types.MustNewTimeFromString("2019-05-30T19:44:46.461Z"),
            ID: unifiedgosdk.Pointer("8423abd6-27fc-4f31-9bda-1e4c3f775f56"),
            IsReplacingOriginal: unifiedgosdk.Pointer(false),
            Metadata: []shared.MessagingMetadata{},
            Type: shared.MessagingEventTypeButtonClick.ToPointer(),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.MessagingEvent != nil {
        switch res.MessagingEvent.Mapped.Type {
            case shared.MessagingEventMappedTypeMapOfAny:
                // res.MessagingEvent.Mapped.MapOfAny is populated
            case shared.MessagingEventMappedTypeStr:
                // res.MessagingEvent.Mapped.Str is populated
            case shared.MessagingEventMappedTypeNumber:
                // res.MessagingEvent.Mapped.Number is populated
            case shared.MessagingEventMappedTypeBoolean:
                // res.MessagingEvent.Mapped.Boolean is populated
            case shared.MessagingEventMappedTypeArrayOfMessagingEvent5:
                // res.MessagingEvent.Mapped.ArrayOfMessagingEvent5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [operations.UpdateMessagingEventRequest](../../pkg/models/operations/updatemessagingeventrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.UpdateMessagingEventResponse](../../pkg/models/operations/updatemessagingeventresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |