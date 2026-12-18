# ListEnrichLocationsRequest


## Fields

| Field                                                | Type                                                 | Required                                             | Description                                          |
| ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- |
| `Address`                                            | `*string`                                            | :heavy_minus_sign:                                   | The address to geocode, as one line of text          |
| `Address1`                                           | `*string`                                            | :heavy_minus_sign:                                   | The street address to geocode                        |
| `Address2`                                           | `*string`                                            | :heavy_minus_sign:                                   | The second line of the street address                |
| `City`                                               | `*string`                                            | :heavy_minus_sign:                                   | The city of the address                              |
| `ConnectionID`                                       | `string`                                             | :heavy_check_mark:                                   | ID of the connection                                 |
| `Country`                                            | `*string`                                            | :heavy_minus_sign:                                   | The country of the address                           |
| `CountryCode`                                        | `*string`                                            | :heavy_minus_sign:                                   | The ISO 3166-1 alpha-2 country code of the address   |
| `Latitude`                                           | `*float64`                                           | :heavy_minus_sign:                                   | The latitude to reverse geocode, in decimal degrees  |
| `Longitude`                                          | `*float64`                                           | :heavy_minus_sign:                                   | The longitude to reverse geocode, in decimal degrees |
| `PostalCode`                                         | `*string`                                            | :heavy_minus_sign:                                   | The postal code of the address                       |
| `Region`                                             | `*string`                                            | :heavy_minus_sign:                                   | The region, state or province of the address         |
| `RegionCode`                                         | `*string`                                            | :heavy_minus_sign:                                   | The region code of the address                       |