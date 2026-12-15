# SearchEnrichPeopleRequest


## Fields

| Field                                  | Type                                   | Required                               | Description                            |
| -------------------------------------- | -------------------------------------- | -------------------------------------- | -------------------------------------- |
| `CompanyDomain`                        | `*string`                              | :heavy_minus_sign:                     | People at the company with this domain |
| `ConnectionID`                         | `string`                               | :heavy_check_mark:                     | ID of the connection                   |
| `Limit`                                | `*float64`                             | :heavy_minus_sign:                     | The most results to return             |
| `Offset`                               | `*float64`                             | :heavy_minus_sign:                     | How many results to skip               |
| `Query`                                | `*string`                              | :heavy_minus_sign:                     | A keyword or name to match             |
| `Title`                                | `*string`                              | :heavy_minus_sign:                     | Job titles, comma-separated            |