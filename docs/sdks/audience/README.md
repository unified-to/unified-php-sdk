# Audience

## Overview

### Available Operations

* [createAdsAudience](#createadsaudience) - Create an audience
* [getAdsAudience](#getadsaudience) - Retrieve an audience
* [listAdsAudiences](#listadsaudiences) - List all audiences
* [patchAdsAudience](#patchadsaudience) - Update an audience
* [removeAdsAudience](#removeadsaudience) - Remove an audience
* [updateAdsAudience](#updateadsaudience) - Update an audience

## createAdsAudience

Creates a AdsAudience. Provide the unified AdsAudience fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsAudience.

### Example Usage

<!-- UsageSnippet language="php" operationID="createAdsAudience" method="post" path="/ads/{connection_id}/audience" example="ads_audience" -->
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

$request = new Operations\CreateAdsAudienceRequest(
    adsAudience: new Shared\AdsAudience(
        createdAt: Utils\Utils::parseDateTime('2023-11-10T10:18:59.315Z'),
        id: '25f1f7f4-a7f9-4a2f-99fc-7de2f82d1819',
        isReadOnly: false,
        matchRatePercent: 32,
        membershipDurationDays: 30,
        metadata: [],
        name: 'Customers',
        size: 352652,
        status: Shared\AdsAudienceStatus::Active,
        type: Shared\AdsAudienceType::Lookalike,
        updatedAt: Utils\Utils::parseDateTime('2024-09-20T21:33:10.351Z'),
    ),
    connectionId: '<id>',
);

$response = $sdk->audience->createAdsAudience(
    request: $request
);

if ($response->adsAudience !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `$request`                                                                                 | [Operations\CreateAdsAudienceRequest](../../Models/Operations/CreateAdsAudienceRequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |

### Response

**[?Operations\CreateAdsAudienceResponse](../../Models/Operations/CreateAdsAudienceResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getAdsAudience

Retrieves a single AdsAudience by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getAdsAudience" method="get" path="/ads/{connection_id}/audience/{id}" -->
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

$request = new Operations\GetAdsAudienceRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->audience->getAdsAudience(
    request: $request
);

if ($response->adsAudience !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                            | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `$request`                                                                           | [Operations\GetAdsAudienceRequest](../../Models/Operations/GetAdsAudienceRequest.md) | :heavy_check_mark:                                                                   | The request object to use for the request.                                           |

### Response

**[?Operations\GetAdsAudienceResponse](../../Models/Operations/GetAdsAudienceResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listAdsAudiences

Returns a list of AdsAudiences. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listAdsAudiences" method="get" path="/ads/{connection_id}/audience" -->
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

$request = new Operations\ListAdsAudiencesRequest(
    connectionId: '<id>',
);

$response = $sdk->audience->listAdsAudiences(
    request: $request
);

if ($response->adsAudiences !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `$request`                                                                               | [Operations\ListAdsAudiencesRequest](../../Models/Operations/ListAdsAudiencesRequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |

### Response

**[?Operations\ListAdsAudiencesResponse](../../Models/Operations/ListAdsAudiencesResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchAdsAudience

Updates the AdsAudience identified by `id`. Provide the unified AdsAudience fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchAdsAudience" method="patch" path="/ads/{connection_id}/audience/{id}" example="ads_audience" -->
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

$request = new Operations\PatchAdsAudienceRequest(
    adsAudience: new Shared\AdsAudience(
        createdAt: Utils\Utils::parseDateTime('2023-11-10T10:18:59.315Z'),
        id: '8656bfc3-d904-48a8-9dcd-f9ad552cd391',
        isReadOnly: false,
        matchRatePercent: 32,
        membershipDurationDays: 30,
        metadata: [],
        name: 'Customers',
        size: 352652,
        status: Shared\AdsAudienceStatus::Active,
        type: Shared\AdsAudienceType::Lookalike,
        updatedAt: Utils\Utils::parseDateTime('2024-09-20T21:33:10.369Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->audience->patchAdsAudience(
    request: $request
);

if ($response->adsAudience !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `$request`                                                                               | [Operations\PatchAdsAudienceRequest](../../Models/Operations/PatchAdsAudienceRequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |

### Response

**[?Operations\PatchAdsAudienceResponse](../../Models/Operations/PatchAdsAudienceResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## removeAdsAudience

Deletes the AdsAudience identified by `id`.

### Example Usage

<!-- UsageSnippet language="php" operationID="removeAdsAudience" method="delete" path="/ads/{connection_id}/audience/{id}" -->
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

$request = new Operations\RemoveAdsAudienceRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->audience->removeAdsAudience(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `$request`                                                                                 | [Operations\RemoveAdsAudienceRequest](../../Models/Operations/RemoveAdsAudienceRequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |

### Response

**[?Operations\RemoveAdsAudienceResponse](../../Models/Operations/RemoveAdsAudienceResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updateAdsAudience

Updates the AdsAudience identified by `id`. Provide the unified AdsAudience fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="updateAdsAudience" method="put" path="/ads/{connection_id}/audience/{id}" example="ads_audience" -->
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

$request = new Operations\UpdateAdsAudienceRequest(
    adsAudience: new Shared\AdsAudience(
        createdAt: Utils\Utils::parseDateTime('2023-11-10T10:18:59.315Z'),
        id: '8656bfc3-d904-48a8-9dcd-f9ad552cd391',
        isReadOnly: false,
        matchRatePercent: 32,
        membershipDurationDays: 30,
        metadata: [],
        name: 'Customers',
        size: 352652,
        status: Shared\AdsAudienceStatus::Active,
        type: Shared\AdsAudienceType::Lookalike,
        updatedAt: Utils\Utils::parseDateTime('2024-09-20T21:33:10.369Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->audience->updateAdsAudience(
    request: $request
);

if ($response->adsAudience !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `$request`                                                                                 | [Operations\UpdateAdsAudienceRequest](../../Models/Operations/UpdateAdsAudienceRequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |

### Response

**[?Operations\UpdateAdsAudienceResponse](../../Models/Operations/UpdateAdsAudienceResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |