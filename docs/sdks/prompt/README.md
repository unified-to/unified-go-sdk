# Prompt

## Overview

### Available Operations

* [CreateGenaiPrompt](#creategenaiprompt) - Create a prompt

## CreateGenaiPrompt

Creates a GenaiPrompt. Provide the unified GenaiPrompt fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created GenaiPrompt.

### Example Usage

<!-- UsageSnippet language="go" operationID="createGenaiPrompt" method="post" path="/genai/{connection_id}/prompt" example="genai_prompt" -->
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

    res, err := s.Prompt.CreateGenaiPrompt(ctx, operations.CreateGenaiPromptRequest{
        GenaiPrompt: shared.GenaiPrompt{
            HasThread: unifiedgosdk.Pointer(true),
            ID: unifiedgosdk.Pointer("9SIZCOoV6IURtvsgsUyLAAaM"),
            MaxTokens: unifiedgosdk.Pointer[float64](0.4677782787475735),
            McpAuthorizationToken: unifiedgosdk.Pointer("45c837a2-ed2d-458f-b4bc-782f4a6b065b"),
            McpDeferredTools: []string{},
            McpURL: unifiedgosdk.Pointer("https://svelte-offset.net"),
            Messages: []shared.GenaiContent{
                shared.GenaiContent{
                    Content: "Facere statua depulso speciosus xiphias soleo trepide crinis crapula balbus.",
                    Images: []string{},
                    Role: shared.RoleAssistant.ToPointer(),
                },
                shared.GenaiContent{
                    Content: "Circumvenio una demitto ventito chirographum culpo vos cohibeo complectus speciosus.",
                    Images: []string{},
                    Role: shared.RoleSystem.ToPointer(),
                },
            },
            Responses: []string{
                "Vereor pecco avarus derideo sumptus.",
            },
            Temperature: unifiedgosdk.Pointer[float64](0.0),
            TokensUsed: unifiedgosdk.Pointer[float64](975.0),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.GenaiPrompt != nil {
        switch res.GenaiPrompt.Mapped.Type {
            case shared.GenaiPromptMappedTypeMapOfAny:
                // res.GenaiPrompt.Mapped.MapOfAny is populated
            case shared.GenaiPromptMappedTypeStr:
                // res.GenaiPrompt.Mapped.Str is populated
            case shared.GenaiPromptMappedTypeNumber:
                // res.GenaiPrompt.Mapped.Number is populated
            case shared.GenaiPromptMappedTypeBoolean:
                // res.GenaiPrompt.Mapped.Boolean is populated
            case shared.GenaiPromptMappedTypeArrayOfGenaiPrompt5:
                // res.GenaiPrompt.Mapped.ArrayOfGenaiPrompt5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.CreateGenaiPromptRequest](../../pkg/models/operations/creategenaipromptrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.CreateGenaiPromptResponse](../../pkg/models/operations/creategenaipromptresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |