# PropertyApiCallUsageTotals

Sum of all the rows


## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `billableCalls`                                                          | *float*                                                                  | :heavy_check_mark:                                                       | Billable API calls: the calls that count toward the plan and the invoice |
| `nonBillableCalls`                                                       | *float*                                                                  | :heavy_check_mark:                                                       | API calls that are not billable (total_calls minus billable_calls)       |
| `totalCalls`                                                             | *float*                                                                  | :heavy_check_mark:                                                       | All API calls, billable or not                                           |