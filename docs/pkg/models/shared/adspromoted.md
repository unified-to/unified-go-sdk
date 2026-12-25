# AdsPromoted

Promoted entity (e.g. page, app, product, tweet) for ads create


## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `ID`                                                                            | `string`                                                                        | :heavy_check_mark:                                                              | N/A                                                                             |
| `Mapped`                                                                        | [*shared.AdsPromotedMapped](../../../pkg/models/shared/adspromotedmapped.md)    | :heavy_minus_sign:                                                              | Values from this connection's saved field mappings, keyed by the mapping's name |
| `Metadata`                                                                      | [][shared.AdsMetadata](../../../pkg/models/shared/adsmetadata.md)               | :heavy_minus_sign:                                                              | N/A                                                                             |
| `Name`                                                                          | `*string`                                                                       | :heavy_minus_sign:                                                              | N/A                                                                             |
| `Raw`                                                                           | map[string]`any`                                                                | :heavy_minus_sign:                                                              | N/A                                                                             |
| `Type`                                                                          | [shared.AdsPromotedType](../../../pkg/models/shared/adspromotedtype.md)         | :heavy_check_mark:                                                              | Promoted entity types for ads_promoted list endpoint                            |