# Decision

## Overview

### Available Operations

* [CreateGenaiDecision](#creategenaidecision) - Create a decision

## CreateGenaiDecision

Creates a GenaiDecision. Provide the unified GenaiDecision fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created GenaiDecision.

### Example Usage

<!-- UsageSnippet language="go" operationID="createGenaiDecision" method="post" path="/genai/{connection_id}/decision" example="genai_decision" -->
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

    res, err := s.Decision.CreateGenaiDecision(ctx, operations.CreateGenaiDecisionRequest{
        GenaiDecision: shared.GenaiDecision{
            Answers: []shared.GenaiAnswer{
                shared.GenaiAnswer{
                    Confidence: unifiedgosdk.Pointer[float64](0.7631093072704971),
                    ID: "o0ysSc4S",
                    Probabilities: []shared.GenaiAnswerProbability{
                        shared.GenaiAnswerProbability{
                            Option: "qui",
                            Probability: 0.1041784395929426,
                        },
                        shared.GenaiAnswerProbability{
                            Option: "advenio",
                            Probability: 0.020018219016492367,
                        },
                    },
                    Score: unifiedgosdk.Pointer[float64](0.19052154896780849),
                    Type: shared.GenaiAnswerTypeScore,
                    Value: unifiedgosdk.Pointer("conor"),
                },
                shared.GenaiAnswer{
                    Confidence: unifiedgosdk.Pointer[float64](0.8946057627908885),
                    ID: "clBft6dQ",
                    Probabilities: []shared.GenaiAnswerProbability{
                        shared.GenaiAnswerProbability{
                            Option: "comitatus",
                            Probability: 0.7115685022436082,
                        },
                    },
                    Score: unifiedgosdk.Pointer[float64](0.9313188439700752),
                    Type: shared.GenaiAnswerTypeChoice,
                    Value: unifiedgosdk.Pointer("spoliatio"),
                },
            },
            Messages: []shared.GenaiContent{
                shared.GenaiContent{
                    Content: "Aequitas voluptas carpo perferendis voluptates tamisium expedita urbanus.",
                    Images: []string{},
                    Role: shared.RoleUser.ToPointer(),
                },
                shared.GenaiContent{
                    Content: "Summisse temptatio vicissitudo alius patria tot perspiciatis triduana agnitio.",
                    Images: []string{},
                    Role: shared.RoleSystem.ToPointer(),
                },
            },
            Questions: []shared.GenaiQuestion{
                shared.GenaiQuestion{
                    ID: "x3Rd3fyG",
                    Instructions: "Suggero dedico sumo theatrum conitor tres aestivus defendo damnatio terminatio.",
                    Options: []string{
                        "vulgo",
                        "caterva",
                    },
                    Type: shared.GenaiQuestionTypeBoolean,
                },
                shared.GenaiQuestion{
                    ID: "MXDj653v",
                    Instructions: "Voluptatem centum unde cervus defessus allatus amitto summisse.",
                    Options: []string{
                        "vita",
                        "sursum",
                    },
                    Type: shared.GenaiQuestionTypeBoolean,
                },
            },
            TokensUsed: unifiedgosdk.Pointer[float64](325.0),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.GenaiDecision != nil {
        switch res.GenaiDecision.Mapped.Type {
            case shared.GenaiDecisionMappedTypeMapOfAny:
                // res.GenaiDecision.Mapped.MapOfAny is populated
            case shared.GenaiDecisionMappedTypeStr:
                // res.GenaiDecision.Mapped.Str is populated
            case shared.GenaiDecisionMappedTypeNumber:
                // res.GenaiDecision.Mapped.Number is populated
            case shared.GenaiDecisionMappedTypeBoolean:
                // res.GenaiDecision.Mapped.Boolean is populated
            case shared.GenaiDecisionMappedTypeArrayOfGenaiDecision5:
                // res.GenaiDecision.Mapped.ArrayOfGenaiDecision5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.CreateGenaiDecisionRequest](../../pkg/models/operations/creategenaidecisionrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.CreateGenaiDecisionResponse](../../pkg/models/operations/creategenaidecisionresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |