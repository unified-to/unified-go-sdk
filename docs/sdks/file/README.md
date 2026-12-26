# File

## Overview

### Available Operations

* [CreatePrintingFile](#createprintingfile) - Create a file
* [CreateStorageFile](#createstoragefile) - Create a file
* [GetPrintingFile](#getprintingfile) - Retrieve a file
* [GetStorageFile](#getstoragefile) - Retrieve a file
* [ListPrintingFiles](#listprintingfiles) - List all files
* [ListStorageFiles](#liststoragefiles) - List all files
* [PatchStorageFile](#patchstoragefile) - Update a file
* [RemoveStorageFile](#removestoragefile) - Remove a file
* [UpdateStorageFile](#updatestoragefile) - Update a file

## CreatePrintingFile

Creates a PrintingFile. Provide the unified PrintingFile fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PrintingFile.

### Example Usage

<!-- UsageSnippet language="go" operationID="createPrintingFile" method="post" path="/printing/{connection_id}/file" example="printing_file" -->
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

    res, err := s.File.CreatePrintingFile(ctx, operations.CreatePrintingFileRequest{
        PrintingFile: shared.PrintingFile{
            CreatedAt: types.MustNewTimeFromString("2020-10-22T04:25:39.825Z"),
            Dpi: unifiedgosdk.Pointer[float64](300.0),
            Height: unifiedgosdk.Pointer[float64](5400.0),
            ID: unifiedgosdk.Pointer("886081fe-21d6-44b1-b3e6-efbc3d909f45"),
            Metadata: []shared.PrintingMetadata{},
            MimeType: unifiedgosdk.Pointer("image/jpeg"),
            Name: unifiedgosdk.Pointer("blond-ecliptic.jpg"),
            PreviewURL: unifiedgosdk.Pointer("https://picsum.photos/seed/aATvhmNA/400/400"),
            Size: unifiedgosdk.Pointer[float64](1956654.0),
            Status: shared.PrintingFileStatusReady.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2020-10-22T04:25:39.825Z"),
            URL: unifiedgosdk.Pointer("https://picsum.photos/seed/XBj97B/2783/172"),
            Width: unifiedgosdk.Pointer[float64](4500.0),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PrintingFile != nil {
        switch res.PrintingFile.Mapped.Type {
            case shared.PrintingFileMappedTypeMapOfAny:
                // res.PrintingFile.Mapped.MapOfAny is populated
            case shared.PrintingFileMappedTypeStr:
                // res.PrintingFile.Mapped.Str is populated
            case shared.PrintingFileMappedTypeNumber:
                // res.PrintingFile.Mapped.Number is populated
            case shared.PrintingFileMappedTypeBoolean:
                // res.PrintingFile.Mapped.Boolean is populated
            case shared.PrintingFileMappedTypeArrayOfPrintingFile5:
                // res.PrintingFile.Mapped.ArrayOfPrintingFile5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.CreatePrintingFileRequest](../../pkg/models/operations/createprintingfilerequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.CreatePrintingFileResponse](../../pkg/models/operations/createprintingfileresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## CreateStorageFile

Creates a StorageFile. Provide the unified StorageFile fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created StorageFile.

### Example Usage

<!-- UsageSnippet language="go" operationID="createStorageFile" method="post" path="/storage/{connection_id}/file" example="storage_file" -->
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

    res, err := s.File.CreateStorageFile(ctx, operations.CreateStorageFileRequest{
        StorageFile: shared.StorageFile{
            CreatedAt: types.MustNewTimeFromString("2021-09-12T16:48:23.774Z"),
            Description: unifiedgosdk.Pointer("Debilito cimentarius virgo acidus thymbra."),
            DownloadURL: unifiedgosdk.Pointer("https://messy-clamp.net/"),
            Hash: unifiedgosdk.Pointer("9d88dda7bc0acaa8472fdef2307f94a1fc355cef"),
            ID: unifiedgosdk.Pointer("d808d249-fc9a-4da5-9869-b21435c79d3a"),
            Metadata: []shared.StorageMetadata{},
            MimeType: unifiedgosdk.Pointer("application/pdf"),
            Name: unifiedgosdk.Pointer("joshingly.pdf"),
            Size: unifiedgosdk.Pointer[float64](1134456.0),
            Tags: []string{
                "derelinquo",
            },
            Type: shared.StorageFileTypeFolder.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2023-02-23T14:15:21.053Z"),
            Version: unifiedgosdk.Pointer("1"),
            WebURL: unifiedgosdk.Pointer("https://likable-widow.org/"),
        },
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.StorageFile != nil {
        switch res.StorageFile.Mapped.Type {
            case shared.StorageFileMappedTypeMapOfAny:
                // res.StorageFile.Mapped.MapOfAny is populated
            case shared.StorageFileMappedTypeStr:
                // res.StorageFile.Mapped.Str is populated
            case shared.StorageFileMappedTypeNumber:
                // res.StorageFile.Mapped.Number is populated
            case shared.StorageFileMappedTypeBoolean:
                // res.StorageFile.Mapped.Boolean is populated
            case shared.StorageFileMappedTypeArrayOfStorageFile5:
                // res.StorageFile.Mapped.ArrayOfStorageFile5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.CreateStorageFileRequest](../../pkg/models/operations/createstoragefilerequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.CreateStorageFileResponse](../../pkg/models/operations/createstoragefileresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetPrintingFile

Retrieves a single PrintingFile by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getPrintingFile" method="get" path="/printing/{connection_id}/file/{id}" -->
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

    res, err := s.File.GetPrintingFile(ctx, operations.GetPrintingFileRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PrintingFile != nil {
        switch res.PrintingFile.Mapped.Type {
            case shared.PrintingFileMappedTypeMapOfAny:
                // res.PrintingFile.Mapped.MapOfAny is populated
            case shared.PrintingFileMappedTypeStr:
                // res.PrintingFile.Mapped.Str is populated
            case shared.PrintingFileMappedTypeNumber:
                // res.PrintingFile.Mapped.Number is populated
            case shared.PrintingFileMappedTypeBoolean:
                // res.PrintingFile.Mapped.Boolean is populated
            case shared.PrintingFileMappedTypeArrayOfPrintingFile5:
                // res.PrintingFile.Mapped.ArrayOfPrintingFile5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.GetPrintingFileRequest](../../pkg/models/operations/getprintingfilerequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.GetPrintingFileResponse](../../pkg/models/operations/getprintingfileresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetStorageFile

Retrieves a single StorageFile by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="go" operationID="getStorageFile" method="get" path="/storage/{connection_id}/file/{id}" -->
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

    res, err := s.File.GetStorageFile(ctx, operations.GetStorageFileRequest{
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.StorageFile != nil {
        switch res.StorageFile.Mapped.Type {
            case shared.StorageFileMappedTypeMapOfAny:
                // res.StorageFile.Mapped.MapOfAny is populated
            case shared.StorageFileMappedTypeStr:
                // res.StorageFile.Mapped.Str is populated
            case shared.StorageFileMappedTypeNumber:
                // res.StorageFile.Mapped.Number is populated
            case shared.StorageFileMappedTypeBoolean:
                // res.StorageFile.Mapped.Boolean is populated
            case shared.StorageFileMappedTypeArrayOfStorageFile5:
                // res.StorageFile.Mapped.ArrayOfStorageFile5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [operations.GetStorageFileRequest](../../pkg/models/operations/getstoragefilerequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.GetStorageFileResponse](../../pkg/models/operations/getstoragefileresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListPrintingFiles

Returns a list of PrintingFiles. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listPrintingFiles" method="get" path="/printing/{connection_id}/file" -->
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

    res, err := s.File.ListPrintingFiles(ctx, operations.ListPrintingFilesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PrintingFiles != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.ListPrintingFilesRequest](../../pkg/models/operations/listprintingfilesrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.ListPrintingFilesResponse](../../pkg/models/operations/listprintingfilesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListStorageFiles

Returns a list of StorageFiles. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="go" operationID="listStorageFiles" method="get" path="/storage/{connection_id}/file" -->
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

    res, err := s.File.ListStorageFiles(ctx, operations.ListStorageFilesRequest{
        ConnectionID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.StorageFiles != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.ListStorageFilesRequest](../../pkg/models/operations/liststoragefilesrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.ListStorageFilesResponse](../../pkg/models/operations/liststoragefilesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PatchStorageFile

Updates the StorageFile identified by `id`. Provide the unified StorageFile fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="patchStorageFile" method="patch" path="/storage/{connection_id}/file/{id}" example="storage_file" -->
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

    res, err := s.File.PatchStorageFile(ctx, operations.PatchStorageFileRequest{
        StorageFile: shared.StorageFile{
            CreatedAt: types.MustNewTimeFromString("2021-09-12T16:48:23.774Z"),
            Description: unifiedgosdk.Pointer("Debilito cimentarius virgo acidus thymbra."),
            DownloadURL: unifiedgosdk.Pointer("https://messy-clamp.net/"),
            Hash: unifiedgosdk.Pointer("9d88dda7bc0acaa8472fdef2307f94a1fc355cef"),
            ID: unifiedgosdk.Pointer("31b2ace1-aec0-4f4c-8cef-e3c3666fd207"),
            Metadata: []shared.StorageMetadata{},
            MimeType: unifiedgosdk.Pointer("application/pdf"),
            Name: unifiedgosdk.Pointer("joshingly.pdf"),
            Size: unifiedgosdk.Pointer[float64](1134456.0),
            Tags: []string{
                "derelinquo",
            },
            Type: shared.StorageFileTypeFolder.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2023-02-23T14:15:21.055Z"),
            Version: unifiedgosdk.Pointer("1"),
            WebURL: unifiedgosdk.Pointer("https://likable-widow.org/"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.StorageFile != nil {
        switch res.StorageFile.Mapped.Type {
            case shared.StorageFileMappedTypeMapOfAny:
                // res.StorageFile.Mapped.MapOfAny is populated
            case shared.StorageFileMappedTypeStr:
                // res.StorageFile.Mapped.Str is populated
            case shared.StorageFileMappedTypeNumber:
                // res.StorageFile.Mapped.Number is populated
            case shared.StorageFileMappedTypeBoolean:
                // res.StorageFile.Mapped.Boolean is populated
            case shared.StorageFileMappedTypeArrayOfStorageFile5:
                // res.StorageFile.Mapped.ArrayOfStorageFile5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.PatchStorageFileRequest](../../pkg/models/operations/patchstoragefilerequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.PatchStorageFileResponse](../../pkg/models/operations/patchstoragefileresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## RemoveStorageFile

Deletes the StorageFile identified by `id`.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeStorageFile" method="delete" path="/storage/{connection_id}/file/{id}" -->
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

    res, err := s.File.RemoveStorageFile(ctx, operations.RemoveStorageFileRequest{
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

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.RemoveStorageFileRequest](../../pkg/models/operations/removestoragefilerequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.RemoveStorageFileResponse](../../pkg/models/operations/removestoragefileresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## UpdateStorageFile

Updates the StorageFile identified by `id`. Provide the unified StorageFile fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateStorageFile" method="put" path="/storage/{connection_id}/file/{id}" example="storage_file" -->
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

    res, err := s.File.UpdateStorageFile(ctx, operations.UpdateStorageFileRequest{
        StorageFile: shared.StorageFile{
            CreatedAt: types.MustNewTimeFromString("2021-09-12T16:48:23.774Z"),
            Description: unifiedgosdk.Pointer("Debilito cimentarius virgo acidus thymbra."),
            DownloadURL: unifiedgosdk.Pointer("https://messy-clamp.net/"),
            Hash: unifiedgosdk.Pointer("9d88dda7bc0acaa8472fdef2307f94a1fc355cef"),
            ID: unifiedgosdk.Pointer("31b2ace1-aec0-4f4c-8cef-e3c3666fd207"),
            Metadata: []shared.StorageMetadata{},
            MimeType: unifiedgosdk.Pointer("application/pdf"),
            Name: unifiedgosdk.Pointer("joshingly.pdf"),
            Size: unifiedgosdk.Pointer[float64](1134456.0),
            Tags: []string{
                "derelinquo",
            },
            Type: shared.StorageFileTypeFolder.ToPointer(),
            UpdatedAt: types.MustNewTimeFromString("2023-02-23T14:15:21.055Z"),
            Version: unifiedgosdk.Pointer("1"),
            WebURL: unifiedgosdk.Pointer("https://likable-widow.org/"),
        },
        ConnectionID: "<id>",
        ID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.StorageFile != nil {
        switch res.StorageFile.Mapped.Type {
            case shared.StorageFileMappedTypeMapOfAny:
                // res.StorageFile.Mapped.MapOfAny is populated
            case shared.StorageFileMappedTypeStr:
                // res.StorageFile.Mapped.Str is populated
            case shared.StorageFileMappedTypeNumber:
                // res.StorageFile.Mapped.Number is populated
            case shared.StorageFileMappedTypeBoolean:
                // res.StorageFile.Mapped.Boolean is populated
            case shared.StorageFileMappedTypeArrayOfStorageFile5:
                // res.StorageFile.Mapped.ArrayOfStorageFile5 is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.UpdateStorageFileRequest](../../pkg/models/operations/updatestoragefilerequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.UpdateStorageFileResponse](../../pkg/models/operations/updatestoragefileresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |