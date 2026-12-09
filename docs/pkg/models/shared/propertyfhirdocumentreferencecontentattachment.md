# PropertyFhirDocumentReferenceContentAttachment

Where to access the document


## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `ContentType`                                                         | `*string`                                                             | :heavy_minus_sign:                                                    | Mime type of the content, with charset etc.                           |
| `Creation`                                                            | `*string`                                                             | :heavy_minus_sign:                                                    | Date attachment was first created                                     |
| `Data`                                                                | `*string`                                                             | :heavy_minus_sign:                                                    | Data inline, base64ed                                                 |
| `Extension`                                                           | [][shared.FhirExtension](../../../pkg/models/shared/fhirextension.md) | :heavy_minus_sign:                                                    | data-absent-reason when nothing is known about the content            |
| `Title`                                                               | `*string`                                                             | :heavy_minus_sign:                                                    | Label to display in place of the data                                 |
| `URL`                                                                 | `*string`                                                             | :heavy_minus_sign:                                                    | Uri where the data can be found                                       |