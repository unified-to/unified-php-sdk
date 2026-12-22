# Conversion

## Overview

### Available Operations

* [createAdsConversion](#createadsconversion) - Create a conversion
* [getAdsConversion](#getadsconversion) - Retrieve a conversion
* [getAffiliateConversion](#getaffiliateconversion) - Retrieve a conversion
* [listAdsConversions](#listadsconversions) - List all conversions
* [listAffiliateConversions](#listaffiliateconversions) - List all conversions
* [patchAdsConversion](#patchadsconversion) - Update a conversion
* [removeAdsConversion](#removeadsconversion) - Remove a conversion
* [updateAdsConversion](#updateadsconversion) - Update a conversion

## createAdsConversion

Creates a AdsConversion. Provide the unified AdsConversion fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsConversion.

### Example Usage

<!-- UsageSnippet language="php" operationID="createAdsConversion" method="post" path="/ads/{connection_id}/conversion" example="ads_conversion" -->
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

$request = new Operations\CreateAdsConversionRequest(
    adsConversion: new Shared\AdsConversion(
        category: Shared\AdsConversionCategory::Download,
        countType: Shared\CountType::One,
        createdAt: Utils\Utils::parseDateTime('2023-01-11T01:33:27.791Z'),
        currency: 'USD',
        defaultValueAmount: 61.52031909348443,
        id: 'a5e1b3e7-6d42-49db-9636-d434baf6b19d',
        metadata: [],
        name: 'Phone call',
        postClickWindowDays: 30,
        postViewWindowDays: 1,
        status: Shared\AdsConversionStatus::Active,
        type: Shared\AdsConversionType::Other,
        updatedAt: Utils\Utils::parseDateTime('2026-10-27T14:01:43.614Z'),
        urlRules: [
            new Shared\AdsConversionUrlRule(
                matchType: Shared\MatchType::Contains,
                value: 'thank-you',
            ),
        ],
    ),
    connectionId: '<id>',
);

$response = $sdk->conversion->createAdsConversion(
    request: $request
);

if ($response->adsConversion !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\CreateAdsConversionRequest](../../Models/Operations/CreateAdsConversionRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\CreateAdsConversionResponse](../../Models/Operations/CreateAdsConversionResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getAdsConversion

Retrieves a single AdsConversion by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getAdsConversion" method="get" path="/ads/{connection_id}/conversion/{id}" -->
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

$request = new Operations\GetAdsConversionRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->conversion->getAdsConversion(
    request: $request
);

if ($response->adsConversion !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `$request`                                                                               | [Operations\GetAdsConversionRequest](../../Models/Operations/GetAdsConversionRequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |

### Response

**[?Operations\GetAdsConversionResponse](../../Models/Operations/GetAdsConversionResponse.md)**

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

$response = $sdk->conversion->getAffiliateConversion(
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

## listAdsConversions

Returns a list of AdsConversions. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listAdsConversions" method="get" path="/ads/{connection_id}/conversion" -->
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

$request = new Operations\ListAdsConversionsRequest(
    connectionId: '<id>',
);

$response = $sdk->conversion->listAdsConversions(
    request: $request
);

if ($response->adsConversions !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `$request`                                                                                   | [Operations\ListAdsConversionsRequest](../../Models/Operations/ListAdsConversionsRequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |

### Response

**[?Operations\ListAdsConversionsResponse](../../Models/Operations/ListAdsConversionsResponse.md)**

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

$response = $sdk->conversion->listAffiliateConversions(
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

## patchAdsConversion

Updates the AdsConversion identified by `id`. Provide the unified AdsConversion fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchAdsConversion" method="patch" path="/ads/{connection_id}/conversion/{id}" example="ads_conversion" -->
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

$request = new Operations\PatchAdsConversionRequest(
    adsConversion: new Shared\AdsConversion(
        category: Shared\AdsConversionCategory::Download,
        countType: Shared\CountType::One,
        createdAt: Utils\Utils::parseDateTime('2023-01-11T01:33:27.791Z'),
        currency: 'USD',
        defaultValueAmount: 61.52031909348443,
        id: 'f5c15c7a-6d6b-49d7-aaea-ca601914a6c5',
        metadata: [],
        name: 'Phone call',
        postClickWindowDays: 30,
        postViewWindowDays: 1,
        status: Shared\AdsConversionStatus::Active,
        type: Shared\AdsConversionType::Other,
        updatedAt: Utils\Utils::parseDateTime('2026-10-27T14:01:43.619Z'),
        urlRules: [
            new Shared\AdsConversionUrlRule(
                matchType: Shared\MatchType::Contains,
                value: 'thank-you',
            ),
        ],
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->conversion->patchAdsConversion(
    request: $request
);

if ($response->adsConversion !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `$request`                                                                                   | [Operations\PatchAdsConversionRequest](../../Models/Operations/PatchAdsConversionRequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |

### Response

**[?Operations\PatchAdsConversionResponse](../../Models/Operations/PatchAdsConversionResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## removeAdsConversion

Deletes the AdsConversion identified by `id`.

### Example Usage

<!-- UsageSnippet language="php" operationID="removeAdsConversion" method="delete" path="/ads/{connection_id}/conversion/{id}" -->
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

$request = new Operations\RemoveAdsConversionRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->conversion->removeAdsConversion(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\RemoveAdsConversionRequest](../../Models/Operations/RemoveAdsConversionRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\RemoveAdsConversionResponse](../../Models/Operations/RemoveAdsConversionResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updateAdsConversion

Updates the AdsConversion identified by `id`. Provide the unified AdsConversion fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="updateAdsConversion" method="put" path="/ads/{connection_id}/conversion/{id}" example="ads_conversion" -->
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

$request = new Operations\UpdateAdsConversionRequest(
    adsConversion: new Shared\AdsConversion(
        category: Shared\AdsConversionCategory::Download,
        countType: Shared\CountType::One,
        createdAt: Utils\Utils::parseDateTime('2023-01-11T01:33:27.791Z'),
        currency: 'USD',
        defaultValueAmount: 61.52031909348443,
        id: 'f5c15c7a-6d6b-49d7-aaea-ca601914a6c5',
        metadata: [],
        name: 'Phone call',
        postClickWindowDays: 30,
        postViewWindowDays: 1,
        status: Shared\AdsConversionStatus::Active,
        type: Shared\AdsConversionType::Other,
        updatedAt: Utils\Utils::parseDateTime('2026-10-27T14:01:43.619Z'),
        urlRules: [
            new Shared\AdsConversionUrlRule(
                matchType: Shared\MatchType::Contains,
                value: 'thank-you',
            ),
        ],
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->conversion->updateAdsConversion(
    request: $request
);

if ($response->adsConversion !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\UpdateAdsConversionRequest](../../Models/Operations/UpdateAdsConversionRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\UpdateAdsConversionResponse](../../Models/Operations/UpdateAdsConversionResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |