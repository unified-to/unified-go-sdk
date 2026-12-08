# PropertyAPICallUsageTotals

Sum of all the rows


## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `BillableCalls`                                                          | `float64`                                                                | :heavy_check_mark:                                                       | Billable API calls: the calls that count toward the plan and the invoice |
| `NonBillableCalls`                                                       | `float64`                                                                | :heavy_check_mark:                                                       | API calls that are not billable (total_calls minus billable_calls)       |
| `TotalCalls`                                                             | `float64`                                                                | :heavy_check_mark:                                                       | All API calls, billable or not                                           |