# Partner

## Overview

### Available Operations

* [createAffiliatePartner](#createaffiliatepartner) - Create a partner
* [getAffiliatePartner](#getaffiliatepartner) - Retrieve a partner
* [listAffiliatePartners](#listaffiliatepartners) - List all partners
* [patchAffiliatePartner](#patchaffiliatepartner) - Update a partner
* [removeAffiliatePartner](#removeaffiliatepartner) - Remove a partner
* [updateAffiliatePartner](#updateaffiliatepartner) - Update a partner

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
        id: '20bfb271-9500-4d1c-830a-1366fd068569',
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
        updatedAt: Utils\Utils::parseDateTime('2024-09-04T20:56:50.613Z'),
        username: 'harry.grant',
    ),
    connectionId: '<id>',
);

$response = $sdk->partner->createAffiliatePartner(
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

$response = $sdk->partner->getAffiliatePartner(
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

$response = $sdk->partner->listAffiliatePartners(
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
        id: '8376be81-45ca-4cff-b533-fed4214d916d',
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
        updatedAt: Utils\Utils::parseDateTime('2024-09-04T20:56:50.618Z'),
        username: 'harry.grant',
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->partner->patchAffiliatePartner(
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

$response = $sdk->partner->removeAffiliatePartner(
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
        id: '8376be81-45ca-4cff-b533-fed4214d916d',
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
        updatedAt: Utils\Utils::parseDateTime('2024-09-04T20:56:50.618Z'),
        username: 'harry.grant',
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->partner->updateAffiliatePartner(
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