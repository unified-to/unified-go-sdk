# APICallUsageRow


## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `BillableCalls`                                                          | `float64`                                                                | :heavy_check_mark:                                                       | Billable API calls: the calls that count toward the plan and the invoice |
| `Day`                                                                    | `*string`                                                                | :heavy_minus_sign:                                                       | Day of the calls (UTC, YYYY-MM-DD); present when grouped by day          |
| `Environment`                                                            | `*string`                                                                | :heavy_minus_sign:                                                       | Environment of the calls; present when grouped by environment            |
| `NonBillableCalls`                                                       | `float64`                                                                | :heavy_check_mark:                                                       | API calls that are not billable (total_calls minus billable_calls)       |
| `TotalCalls`                                                             | `float64`                                                                | :heavy_check_mark:                                                       | All API calls, billable or not                                           |