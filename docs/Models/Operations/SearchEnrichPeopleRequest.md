# SearchEnrichPeopleRequest


## Fields

| Field                                  | Type                                   | Required                               | Description                            |
| -------------------------------------- | -------------------------------------- | -------------------------------------- | -------------------------------------- |
| `companyDomain`                        | *?string*                              | :heavy_minus_sign:                     | People at the company with this domain |
| `connectionId`                         | *string*                               | :heavy_check_mark:                     | ID of the connection                   |
| `limit`                                | *?float*                               | :heavy_minus_sign:                     | The most results to return             |
| `offset`                               | *?float*                               | :heavy_minus_sign:                     | How many results to skip               |
| `query`                                | *?string*                              | :heavy_minus_sign:                     | A keyword or name to match             |
| `title`                                | *?string*                              | :heavy_minus_sign:                     | Job titles, comma-separated            |