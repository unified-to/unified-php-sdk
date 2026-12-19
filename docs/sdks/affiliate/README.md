# Affiliate

## Overview

### Available Operations

* [createAffiliatePartner](#createaffiliatepartner) - Create a partner
* [createAffiliateProgram](#createaffiliateprogram) - Create a program
* [getAffiliateConversion](#getaffiliateconversion) - Retrieve a conversion
* [getAffiliatePartner](#getaffiliatepartner) - Retrieve a partner
* [getAffiliateProgram](#getaffiliateprogram) - Retrieve a program
* [listAffiliateConversions](#listaffiliateconversions) - List all conversions
* [listAffiliatePartners](#listaffiliatepartners) - List all partners
* [listAffiliatePrograms](#listaffiliateprograms) - List all programs
* [listAffiliateReports](#listaffiliatereports) - List all reports
* [patchAffiliatePartner](#patchaffiliatepartner) - Update a partner
* [patchAffiliateProgram](#patchaffiliateprogram) - Update a program
* [removeAffiliatePartner](#removeaffiliatepartner) - Remove a partner
* [removeAffiliateProgram](#removeaffiliateprogram) - Remove a program
* [updateAffiliatePartner](#updateaffiliatepartner) - Update a partner
* [updateAffiliateProgram](#updateaffiliateprogram) - Update a program

## createAffiliatePartner

Creates a AffiliatePartner. Provide the unified AffiliatePartner fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AffiliatePartner.

### Example Usage

<!-- UsageSnippet language="php" operationID="createAffiliatePartner" method="post" path="/affiliate/{connection_id}/partner" example="affiliate_partner" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Unified\Unified_to;
use Unified\Unified_to\Models\Operations;
use Unified\Unified_to\Models\Shared;
use Unified\Unified_to\Utils;

$sdk = Unified_to\UnifiedTo::builder()
    ->setSecurity(
        '<YOUR_API_KEY_HERE>'
    )
    ->build();

$request = new Operations\CreateAffiliatePartnerRequest(
    affiliatePartner: new Shared\AffiliatePartner(
        avatarUrl: 'https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/55.jpg',
        createdAt: Utils\Utils::parseDateTime('2020-05-07T10:20:02.883Z'),
        description: 'Vaco corrumpo deleo censura soleo defaeco stillicidium eligendi.',
        hasCollaborated: false,
        id: '127e5422-55c8-487e-8bc7-dc480ac2cd57',
        metadata: [],
        metrics: [
            new Shared\AffiliateMetric(
                type: Shared\AffiliateMetricType::Followers,
                value: 1077486,
            ),
            new Shared\AffiliateMetric(
                currency: 'USD',
                type: Shared\AffiliateMetricType::Revenue,
                value: 8212.79,
            ),
            new Shared\AffiliateMetric(
                type: Shared\AffiliateMetricType::UnitsSold,
                value: 25160,
            ),
            new Shared\AffiliateMetric(
                type: Shared\AffiliateMetricType::EngagementRate,
                value: 13.37,
            ),
        ],
        name: 'Harry Schumm',
        region: 'VN',
        updatedAt: Utils\Utils::parseDateTime('2024-09-02T06:02:55.943Z'),
        username: 'harry.grant',
    ),
    connectionId: '<id>',
);

$response = $sdk->affiliate->createAffiliatePartner(
    request: $request
);

if ($response->affiliatePartner !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\CreateAffiliatePartnerRequest](../../Models/Operations/CreateAffiliatePartnerRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\CreateAffiliatePartnerResponse](../../Models/Operations/CreateAffiliatePartnerResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## createAffiliateProgram

Creates a AffiliateProgram. Provide the unified AffiliateProgram fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AffiliateProgram.

### Example Usage

<!-- UsageSnippet language="php" operationID="createAffiliateProgram" method="post" path="/affiliate/{connection_id}/program" example="affiliate_program" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Unified\Unified_to;
use Unified\Unified_to\Models\Operations;
use Unified\Unified_to\Models\Shared;
use Unified\Unified_to\Utils;

$sdk = Unified_to\UnifiedTo::builder()
    ->setSecurity(
        '<YOUR_API_KEY_HERE>'
    )
    ->build();

$request = new Operations\CreateAffiliateProgramRequest(
    affiliateProgram: new Shared\AffiliateProgram(
        commissionRate: 23.1,
        createdAt: Utils\Utils::parseDateTime('2022-01-28T02:01:16.336Z'),
        description: 'Summopere acervus triumphus est necessitatibus.',
        endAt: Utils\Utils::parseDateTime('2025-03-29T17:09:41.647Z'),
        hasFreeSample: true,
        id: '14b837e0-83a2-400e-b390-de5ddc62ee20',
        itemIds: [],
        metadata: [],
        metrics: [
            new Shared\AffiliateMetric(
                type: Shared\AffiliateMetricType::InvitedPartners,
                value: 0,
            ),
            new Shared\AffiliateMetric(
                type: Shared\AffiliateMetricType::Products,
                value: 0,
            ),
        ],
        name: 'Handcrafted Baby collaboration',
        partnerIds: [],
        startAt: Utils\Utils::parseDateTime('2025-03-10T20:42:36.514Z'),
        status: Shared\AffiliateProgramStatus::Active,
        type: Shared\AffiliateProgramType::Other,
        updatedAt: Utils\Utils::parseDateTime('2026-07-30T02:57:39.515Z'),
    ),
    connectionId: '<id>',
);

$response = $sdk->affiliate->createAffiliateProgram(
    request: $request
);

if ($response->affiliateProgram !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\CreateAffiliateProgramRequest](../../Models/Operations/CreateAffiliateProgramRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\CreateAffiliateProgramResponse](../../Models/Operations/CreateAffiliateProgramResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getAffiliateConversion

Retrieves a single AffiliateConversion by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getAffiliateConversion" method="get" path="/affiliate/{connection_id}/conversion/{id}" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Unified\Unified_to;
use Unified\Unified_to\Models\Operations;

$sdk = Unified_to\UnifiedTo::builder()
    ->setSecurity(
        '<YOUR_API_KEY_HERE>'
    )
    ->build();

$request = new Operations\GetAffiliateConversionRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->affiliate->getAffiliateConversion(
    request: $request
);

if ($response->affiliateConversion !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\GetAffiliateConversionRequest](../../Models/Operations/GetAffiliateConversionRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\GetAffiliateConversionResponse](../../Models/Operations/GetAffiliateConversionResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getAffiliatePartner

Retrieves a single AffiliatePartner by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getAffiliatePartner" method="get" path="/affiliate/{connection_id}/partner/{id}" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Unified\Unified_to;
use Unified\Unified_to\Models\Operations;

$sdk = Unified_to\UnifiedTo::builder()
    ->setSecurity(
        '<YOUR_API_KEY_HERE>'
    )
    ->build();

$request = new Operations\GetAffiliatePartnerRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->affiliate->getAffiliatePartner(
    request: $request
);

if ($response->affiliatePartner !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\GetAffiliatePartnerRequest](../../Models/Operations/GetAffiliatePartnerRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\GetAffiliatePartnerResponse](../../Models/Operations/GetAffiliatePartnerResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getAffiliateProgram

Retrieves a single AffiliateProgram by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getAffiliateProgram" method="get" path="/affiliate/{connection_id}/program/{id}" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Unified\Unified_to;
use Unified\Unified_to\Models\Operations;

$sdk = Unified_to\UnifiedTo::builder()
    ->setSecurity(
        '<YOUR_API_KEY_HERE>'
    )
    ->build();

$request = new Operations\GetAffiliateProgramRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->affiliate->getAffiliateProgram(
    request: $request
);

if ($response->affiliateProgram !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\GetAffiliateProgramRequest](../../Models/Operations/GetAffiliateProgramRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\GetAffiliateProgramResponse](../../Models/Operations/GetAffiliateProgramResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listAffiliateConversions

Returns a list of AffiliateConversions. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listAffiliateConversions" method="get" path="/affiliate/{connection_id}/conversion" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Unified\Unified_to;
use Unified\Unified_to\Models\Operations;

$sdk = Unified_to\UnifiedTo::builder()
    ->setSecurity(
        '<YOUR_API_KEY_HERE>'
    )
    ->build();

$request = new Operations\ListAffiliateConversionsRequest(
    connectionId: '<id>',
);

$response = $sdk->affiliate->listAffiliateConversions(
    request: $request
);

if ($response->affiliateConversions !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                               | [Operations\ListAffiliateConversionsRequest](../../Models/Operations/ListAffiliateConversionsRequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |

### Response

**[?Operations\ListAffiliateConversionsResponse](../../Models/Operations/ListAffiliateConversionsResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listAffiliatePartners

Returns a list of AffiliatePartners. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listAffiliatePartners" method="get" path="/affiliate/{connection_id}/partner" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Unified\Unified_to;
use Unified\Unified_to\Models\Operations;

$sdk = Unified_to\UnifiedTo::builder()
    ->setSecurity(
        '<YOUR_API_KEY_HERE>'
    )
    ->build();

$request = new Operations\ListAffiliatePartnersRequest(
    connectionId: '<id>',
);

$response = $sdk->affiliate->listAffiliatePartners(
    request: $request
);

if ($response->affiliatePartners !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `$request`                                                                                         | [Operations\ListAffiliatePartnersRequest](../../Models/Operations/ListAffiliatePartnersRequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |

### Response

**[?Operations\ListAffiliatePartnersResponse](../../Models/Operations/ListAffiliatePartnersResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listAffiliatePrograms

Returns a list of AffiliatePrograms. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listAffiliatePrograms" method="get" path="/affiliate/{connection_id}/program" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Unified\Unified_to;
use Unified\Unified_to\Models\Operations;

$sdk = Unified_to\UnifiedTo::builder()
    ->setSecurity(
        '<YOUR_API_KEY_HERE>'
    )
    ->build();

$request = new Operations\ListAffiliateProgramsRequest(
    connectionId: '<id>',
);

$response = $sdk->affiliate->listAffiliatePrograms(
    request: $request
);

if ($response->affiliatePrograms !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `$request`                                                                                         | [Operations\ListAffiliateProgramsRequest](../../Models/Operations/ListAffiliateProgramsRequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |

### Response

**[?Operations\ListAffiliateProgramsResponse](../../Models/Operations/ListAffiliateProgramsResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listAffiliateReports

Returns a list of AffiliateReports. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listAffiliateReports" method="get" path="/affiliate/{connection_id}/report" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Unified\Unified_to;
use Unified\Unified_to\Models\Operations;

$sdk = Unified_to\UnifiedTo::builder()
    ->setSecurity(
        '<YOUR_API_KEY_HERE>'
    )
    ->build();

$request = new Operations\ListAffiliateReportsRequest(
    connectionId: '<id>',
);

$response = $sdk->affiliate->listAffiliateReports(
    request: $request
);

if ($response->affiliateReports !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `$request`                                                                                       | [Operations\ListAffiliateReportsRequest](../../Models/Operations/ListAffiliateReportsRequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |

### Response

**[?Operations\ListAffiliateReportsResponse](../../Models/Operations/ListAffiliateReportsResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchAffiliatePartner

Updates the AffiliatePartner identified by `id`. Provide the unified AffiliatePartner fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchAffiliatePartner" method="patch" path="/affiliate/{connection_id}/partner/{id}" example="affiliate_partner" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Unified\Unified_to;
use Unified\Unified_to\Models\Operations;
use Unified\Unified_to\Models\Shared;
use Unified\Unified_to\Utils;

$sdk = Unified_to\UnifiedTo::builder()
    ->setSecurity(
        '<YOUR_API_KEY_HERE>'
    )
    ->build();

$request = new Operations\PatchAffiliatePartnerRequest(
    affiliatePartner: new Shared\AffiliatePartner(
        avatarUrl: 'https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/55.jpg',
        createdAt: Utils\Utils::parseDateTime('2020-05-07T10:20:02.883Z'),
        description: 'Vaco corrumpo deleo censura soleo defaeco stillicidium eligendi.',
        hasCollaborated: false,
        id: '51d16c21-7cdb-44df-bb2b-442985581d2a',
        metadata: [],
        metrics: [
            new Shared\AffiliateMetric(
                type: Shared\AffiliateMetricType::Followers,
                value: 1077486,
            ),
            new Shared\AffiliateMetric(
                currency: 'USD',
                type: Shared\AffiliateMetricType::Revenue,
                value: 8212.79,
            ),
            new Shared\AffiliateMetric(
                type: Shared\AffiliateMetricType::UnitsSold,
                value: 25160,
            ),
            new Shared\AffiliateMetric(
                type: Shared\AffiliateMetricType::EngagementRate,
                value: 13.37,
            ),
        ],
        name: 'Harry Schumm',
        region: 'VN',
        updatedAt: Utils\Utils::parseDateTime('2024-09-02T06:02:55.947Z'),
        username: 'harry.grant',
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->affiliate->patchAffiliatePartner(
    request: $request
);

if ($response->affiliatePartner !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `$request`                                                                                         | [Operations\PatchAffiliatePartnerRequest](../../Models/Operations/PatchAffiliatePartnerRequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |

### Response

**[?Operations\PatchAffiliatePartnerResponse](../../Models/Operations/PatchAffiliatePartnerResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchAffiliateProgram

Updates the AffiliateProgram identified by `id`. Provide the unified AffiliateProgram fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchAffiliateProgram" method="patch" path="/affiliate/{connection_id}/program/{id}" example="affiliate_program" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Unified\Unified_to;
use Unified\Unified_to\Models\Operations;
use Unified\Unified_to\Models\Shared;
use Unified\Unified_to\Utils;

$sdk = Unified_to\UnifiedTo::builder()
    ->setSecurity(
        '<YOUR_API_KEY_HERE>'
    )
    ->build();

$request = new Operations\PatchAffiliateProgramRequest(
    affiliateProgram: new Shared\AffiliateProgram(
        commissionRate: 23.1,
        createdAt: Utils\Utils::parseDateTime('2022-01-28T02:01:16.336Z'),
        description: 'Summopere acervus triumphus est necessitatibus.',
        endAt: Utils\Utils::parseDateTime('2025-03-29T17:09:41.651Z'),
        hasFreeSample: true,
        id: '6806471b-5a3f-4df7-b312-7ec50c7254c9',
        itemIds: [],
        metadata: [],
        metrics: [
            new Shared\AffiliateMetric(
                type: Shared\AffiliateMetricType::InvitedPartners,
                value: 0,
            ),
            new Shared\AffiliateMetric(
                type: Shared\AffiliateMetricType::Products,
                value: 0,
            ),
        ],
        name: 'Handcrafted Baby collaboration',
        partnerIds: [],
        startAt: Utils\Utils::parseDateTime('2025-03-10T20:42:36.518Z'),
        status: Shared\AffiliateProgramStatus::Active,
        type: Shared\AffiliateProgramType::Other,
        updatedAt: Utils\Utils::parseDateTime('2026-07-30T02:57:39.522Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->affiliate->patchAffiliateProgram(
    request: $request
);

if ($response->affiliateProgram !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `$request`                                                                                         | [Operations\PatchAffiliateProgramRequest](../../Models/Operations/PatchAffiliateProgramRequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |

### Response

**[?Operations\PatchAffiliateProgramResponse](../../Models/Operations/PatchAffiliateProgramResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## removeAffiliatePartner

Deletes the AffiliatePartner identified by `id`.

### Example Usage

<!-- UsageSnippet language="php" operationID="removeAffiliatePartner" method="delete" path="/affiliate/{connection_id}/partner/{id}" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Unified\Unified_to;
use Unified\Unified_to\Models\Operations;

$sdk = Unified_to\UnifiedTo::builder()
    ->setSecurity(
        '<YOUR_API_KEY_HERE>'
    )
    ->build();

$request = new Operations\RemoveAffiliatePartnerRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->affiliate->removeAffiliatePartner(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\RemoveAffiliatePartnerRequest](../../Models/Operations/RemoveAffiliatePartnerRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\RemoveAffiliatePartnerResponse](../../Models/Operations/RemoveAffiliatePartnerResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## removeAffiliateProgram

Deletes the AffiliateProgram identified by `id`.

### Example Usage

<!-- UsageSnippet language="php" operationID="removeAffiliateProgram" method="delete" path="/affiliate/{connection_id}/program/{id}" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Unified\Unified_to;
use Unified\Unified_to\Models\Operations;

$sdk = Unified_to\UnifiedTo::builder()
    ->setSecurity(
        '<YOUR_API_KEY_HERE>'
    )
    ->build();

$request = new Operations\RemoveAffiliateProgramRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->affiliate->removeAffiliateProgram(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\RemoveAffiliateProgramRequest](../../Models/Operations/RemoveAffiliateProgramRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\RemoveAffiliateProgramResponse](../../Models/Operations/RemoveAffiliateProgramResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updateAffiliatePartner

Updates the AffiliatePartner identified by `id`. Provide the unified AffiliatePartner fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="updateAffiliatePartner" method="put" path="/affiliate/{connection_id}/partner/{id}" example="affiliate_partner" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Unified\Unified_to;
use Unified\Unified_to\Models\Operations;
use Unified\Unified_to\Models\Shared;
use Unified\Unified_to\Utils;

$sdk = Unified_to\UnifiedTo::builder()
    ->setSecurity(
        '<YOUR_API_KEY_HERE>'
    )
    ->build();

$request = new Operations\UpdateAffiliatePartnerRequest(
    affiliatePartner: new Shared\AffiliatePartner(
        avatarUrl: 'https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/55.jpg',
        createdAt: Utils\Utils::parseDateTime('2020-05-07T10:20:02.883Z'),
        description: 'Vaco corrumpo deleo censura soleo defaeco stillicidium eligendi.',
        hasCollaborated: false,
        id: '51d16c21-7cdb-44df-bb2b-442985581d2a',
        metadata: [],
        metrics: [
            new Shared\AffiliateMetric(
                type: Shared\AffiliateMetricType::Followers,
                value: 1077486,
            ),
            new Shared\AffiliateMetric(
                currency: 'USD',
                type: Shared\AffiliateMetricType::Revenue,
                value: 8212.79,
            ),
            new Shared\AffiliateMetric(
                type: Shared\AffiliateMetricType::UnitsSold,
                value: 25160,
            ),
            new Shared\AffiliateMetric(
                type: Shared\AffiliateMetricType::EngagementRate,
                value: 13.37,
            ),
        ],
        name: 'Harry Schumm',
        region: 'VN',
        updatedAt: Utils\Utils::parseDateTime('2024-09-02T06:02:55.947Z'),
        username: 'harry.grant',
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->affiliate->updateAffiliatePartner(
    request: $request
);

if ($response->affiliatePartner !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\UpdateAffiliatePartnerRequest](../../Models/Operations/UpdateAffiliatePartnerRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\UpdateAffiliatePartnerResponse](../../Models/Operations/UpdateAffiliatePartnerResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updateAffiliateProgram

Updates the AffiliateProgram identified by `id`. Provide the unified AffiliateProgram fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="updateAffiliateProgram" method="put" path="/affiliate/{connection_id}/program/{id}" example="affiliate_program" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Unified\Unified_to;
use Unified\Unified_to\Models\Operations;
use Unified\Unified_to\Models\Shared;
use Unified\Unified_to\Utils;

$sdk = Unified_to\UnifiedTo::builder()
    ->setSecurity(
        '<YOUR_API_KEY_HERE>'
    )
    ->build();

$request = new Operations\UpdateAffiliateProgramRequest(
    affiliateProgram: new Shared\AffiliateProgram(
        commissionRate: 23.1,
        createdAt: Utils\Utils::parseDateTime('2022-01-28T02:01:16.336Z'),
        description: 'Summopere acervus triumphus est necessitatibus.',
        endAt: Utils\Utils::parseDateTime('2025-03-29T17:09:41.651Z'),
        hasFreeSample: true,
        id: '6806471b-5a3f-4df7-b312-7ec50c7254c9',
        itemIds: [],
        metadata: [],
        metrics: [
            new Shared\AffiliateMetric(
                type: Shared\AffiliateMetricType::InvitedPartners,
                value: 0,
            ),
            new Shared\AffiliateMetric(
                type: Shared\AffiliateMetricType::Products,
                value: 0,
            ),
        ],
        name: 'Handcrafted Baby collaboration',
        partnerIds: [],
        startAt: Utils\Utils::parseDateTime('2025-03-10T20:42:36.518Z'),
        status: Shared\AffiliateProgramStatus::Active,
        type: Shared\AffiliateProgramType::Other,
        updatedAt: Utils\Utils::parseDateTime('2026-07-30T02:57:39.522Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->affiliate->updateAffiliateProgram(
    request: $request
);

if ($response->affiliateProgram !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\UpdateAffiliateProgramRequest](../../Models/Operations/UpdateAffiliateProgramRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\UpdateAffiliateProgramResponse](../../Models/Operations/UpdateAffiliateProgramResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |