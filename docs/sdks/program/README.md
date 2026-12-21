# Program

## Overview

### Available Operations

* [createAffiliateProgram](#createaffiliateprogram) - Create a program
* [getAffiliateProgram](#getaffiliateprogram) - Retrieve a program
* [listAffiliatePrograms](#listaffiliateprograms) - List all programs
* [patchAffiliateProgram](#patchaffiliateprogram) - Update a program
* [removeAffiliateProgram](#removeaffiliateprogram) - Remove a program
* [updateAffiliateProgram](#updateaffiliateprogram) - Update a program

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
        endAt: Utils\Utils::parseDateTime('2025-03-30T09:38:38.607Z'),
        hasFreeSample: true,
        id: '81a89569-86f7-41d9-b181-27921ae22ac5',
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
        startAt: Utils\Utils::parseDateTime('2025-03-11T13:11:33.474Z'),
        status: Shared\AffiliateProgramStatus::Active,
        type: Shared\AffiliateProgramType::Other,
        updatedAt: Utils\Utils::parseDateTime('2026-07-31T02:46:38.760Z'),
    ),
    connectionId: '<id>',
);

$response = $sdk->program->createAffiliateProgram(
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

$response = $sdk->program->getAffiliateProgram(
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

$response = $sdk->program->listAffiliatePrograms(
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
        endAt: Utils\Utils::parseDateTime('2025-03-30T09:38:38.611Z'),
        hasFreeSample: true,
        id: '31c199ca-ff00-4100-afb5-a4aae1214b99',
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
        startAt: Utils\Utils::parseDateTime('2025-03-11T13:11:33.478Z'),
        status: Shared\AffiliateProgramStatus::Active,
        type: Shared\AffiliateProgramType::Other,
        updatedAt: Utils\Utils::parseDateTime('2026-07-31T02:46:38.765Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->program->patchAffiliateProgram(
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

$response = $sdk->program->removeAffiliateProgram(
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
        endAt: Utils\Utils::parseDateTime('2025-03-30T09:38:38.611Z'),
        hasFreeSample: true,
        id: '31c199ca-ff00-4100-afb5-a4aae1214b99',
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
        startAt: Utils\Utils::parseDateTime('2025-03-11T13:11:33.478Z'),
        status: Shared\AffiliateProgramStatus::Active,
        type: Shared\AffiliateProgramType::Other,
        updatedAt: Utils\Utils::parseDateTime('2026-07-31T02:46:38.765Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->program->updateAffiliateProgram(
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