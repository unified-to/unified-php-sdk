# HrisVisa


## Fields

| Field                                                           | Type                                                            | Required                                                        | Description                                                     |
| --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- |
| `countryCode`                                                   | *?string*                                                       | :heavy_minus_sign:                                              | issuing country, ISO 3166-1 alpha-2                             |
| `expiresAt`                                                     | [\DateTime](https://www.php.net/manual/en/class.datetime.php)   | :heavy_minus_sign:                                              | YYYY-MM-DD (ISO-8601 / YYYY-MM-DDTHH:MM:SSZ format)             |
| `issuedAt`                                                      | [\DateTime](https://www.php.net/manual/en/class.datetime.php)   | :heavy_minus_sign:                                              | YYYY-MM-DD (ISO-8601 / YYYY-MM-DDTHH:MM:SSZ format)             |
| `number`                                                        | *?string*                                                       | :heavy_minus_sign:                                              | the visa or work permit number                                  |
| `originalType`                                                  | *?string*                                                       | :heavy_minus_sign:                                              | the integration's visa type (eg. H-1B, Skilled Worker)          |
| `status`                                                        | [?Shared\HrisVisaStatus](../../Models/Shared/HrisVisaStatus.md) | :heavy_minus_sign:                                              | N/A                                                             |
| `type`                                                          | [?Shared\HrisVisaType](../../Models/Shared/HrisVisaType.md)     | :heavy_minus_sign:                                              | whether this is a visa, a work permit or a residence permit     |
| `verifiedAt`                                                    | [\DateTime](https://www.php.net/manual/en/class.datetime.php)   | :heavy_minus_sign:                                              | YYYY-MM-DD (ISO-8601 / YYYY-MM-DDTHH:MM:SSZ format)             |