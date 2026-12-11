# AffiliateMetric


## Fields

| Field                                                                         | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `currency`                                                                    | *?string*                                                                     | :heavy_minus_sign:                                                            | Currency of monetary metrics (REVENUE, COMMISSION)                            |
| `type`                                                                        | [?Shared\AffiliateMetricType](../../Models/Shared/AffiliateMetricType.md)     | :heavy_minus_sign:                                                            | N/A                                                                           |
| `value`                                                                       | *?float*                                                                      | :heavy_minus_sign:                                                            | Rates (COMMISSION_RATE, ENGAGEMENT_RATE) are percentages, e.g. 22.5 for 22.5% |