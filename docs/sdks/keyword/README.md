# Keyword

## Overview

### Available Operations

* [createAdsKeyword](#createadskeyword) - Create a keyword
* [getAdsKeyword](#getadskeyword) - Retrieve a keyword
* [listAdsKeywords](#listadskeywords) - List all keywords
* [patchAdsKeyword](#patchadskeyword) - Update a keyword
* [removeAdsKeyword](#removeadskeyword) - Remove a keyword
* [updateAdsKeyword](#updateadskeyword) - Update a keyword

## createAdsKeyword

Creates a AdsKeyword. Provide the unified AdsKeyword fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsKeyword.

### Example Usage

<!-- UsageSnippet language="php" operationID="createAdsKeyword" method="post" path="/ads/{connection_id}/keyword" example="ads_keyword" -->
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

$request = new Operations\CreateAdsKeywordRequest(
    adsKeyword: new Shared\AdsKeyword(
        approvalStatus: Shared\AdsKeywordApprovalStatus::ApprovedLimited,
        bidAmount: 1.4326869390904902,
        createdAt: Utils\Utils::parseDateTime('2019-02-09T06:31:13.682Z'),
        finalUrl: 'https://focused-utilization.info/',
        id: '5a94d077-dc90-4c8f-b26b-149589207a4d',
        isNegative: false,
        matchType: Shared\AdsKeywordMatchType::Phrase,
        metadata: [],
        qualityScore: 10,
        status: Shared\AdsKeywordStatus::Paused,
        text: 'trail running shoes',
        updatedAt: Utils\Utils::parseDateTime('2020-12-18T07:11:39.962Z'),
    ),
    connectionId: '<id>',
);

$response = $sdk->keyword->createAdsKeyword(
    request: $request
);

if ($response->adsKeyword !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `$request`                                                                               | [Operations\CreateAdsKeywordRequest](../../Models/Operations/CreateAdsKeywordRequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |

### Response

**[?Operations\CreateAdsKeywordResponse](../../Models/Operations/CreateAdsKeywordResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getAdsKeyword

Retrieves a single AdsKeyword by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getAdsKeyword" method="get" path="/ads/{connection_id}/keyword/{id}" -->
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

$request = new Operations\GetAdsKeywordRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->keyword->getAdsKeyword(
    request: $request
);

if ($response->adsKeyword !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `$request`                                                                         | [Operations\GetAdsKeywordRequest](../../Models/Operations/GetAdsKeywordRequest.md) | :heavy_check_mark:                                                                 | The request object to use for the request.                                         |

### Response

**[?Operations\GetAdsKeywordResponse](../../Models/Operations/GetAdsKeywordResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listAdsKeywords

Returns a list of AdsKeywords. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listAdsKeywords" method="get" path="/ads/{connection_id}/keyword" -->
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

$request = new Operations\ListAdsKeywordsRequest(
    connectionId: '<id>',
);

$response = $sdk->keyword->listAdsKeywords(
    request: $request
);

if ($response->adsKeywords !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `$request`                                                                             | [Operations\ListAdsKeywordsRequest](../../Models/Operations/ListAdsKeywordsRequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |

### Response

**[?Operations\ListAdsKeywordsResponse](../../Models/Operations/ListAdsKeywordsResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchAdsKeyword

Updates the AdsKeyword identified by `id`. Provide the unified AdsKeyword fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchAdsKeyword" method="patch" path="/ads/{connection_id}/keyword/{id}" example="ads_keyword" -->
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

$request = new Operations\PatchAdsKeywordRequest(
    adsKeywordPatch: new Shared\AdsKeywordPatch(
        approvalStatus: Shared\AdsKeywordPatchApprovalStatus::ApprovedLimited,
        bidAmount: 1.4326869390904902,
        createdAt: Utils\Utils::parseDateTime('2019-02-09T06:31:13.682Z'),
        finalUrl: 'https://focused-utilization.info/',
        id: '4146d874-50d1-4826-9670-f6a3a3c7a6bd',
        isNegative: false,
        matchType: Shared\AdsKeywordPatchMatchType::Phrase,
        metadata: [],
        qualityScore: 10,
        status: Shared\AdsKeywordPatchStatus::Paused,
        text: 'trail running shoes',
        updatedAt: Utils\Utils::parseDateTime('2020-12-18T07:11:39.964Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->keyword->patchAdsKeyword(
    request: $request
);

if ($response->adsKeyword !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `$request`                                                                             | [Operations\PatchAdsKeywordRequest](../../Models/Operations/PatchAdsKeywordRequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |

### Response

**[?Operations\PatchAdsKeywordResponse](../../Models/Operations/PatchAdsKeywordResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## removeAdsKeyword

Deletes the AdsKeyword identified by `id`.

### Example Usage

<!-- UsageSnippet language="php" operationID="removeAdsKeyword" method="delete" path="/ads/{connection_id}/keyword/{id}" -->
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

$request = new Operations\RemoveAdsKeywordRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->keyword->removeAdsKeyword(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `$request`                                                                               | [Operations\RemoveAdsKeywordRequest](../../Models/Operations/RemoveAdsKeywordRequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |

### Response

**[?Operations\RemoveAdsKeywordResponse](../../Models/Operations/RemoveAdsKeywordResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updateAdsKeyword

Updates the AdsKeyword identified by `id`. Provide the unified AdsKeyword fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="updateAdsKeyword" method="put" path="/ads/{connection_id}/keyword/{id}" example="ads_keyword" -->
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

$request = new Operations\UpdateAdsKeywordRequest(
    adsKeyword: new Shared\AdsKeyword(
        approvalStatus: Shared\AdsKeywordApprovalStatus::ApprovedLimited,
        bidAmount: 1.4326869390904902,
        createdAt: Utils\Utils::parseDateTime('2019-02-09T06:31:13.682Z'),
        finalUrl: 'https://focused-utilization.info/',
        id: 'c9edc9e8-6ec4-4f73-b8ed-f3f5876dec54',
        isNegative: false,
        matchType: Shared\AdsKeywordMatchType::Phrase,
        metadata: [],
        qualityScore: 10,
        status: Shared\AdsKeywordStatus::Paused,
        text: 'trail running shoes',
        updatedAt: Utils\Utils::parseDateTime('2020-12-18T07:11:39.963Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->keyword->updateAdsKeyword(
    request: $request
);

if ($response->adsKeyword !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `$request`                                                                               | [Operations\UpdateAdsKeywordRequest](../../Models/Operations/UpdateAdsKeywordRequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |

### Response

**[?Operations\UpdateAdsKeywordResponse](../../Models/Operations/UpdateAdsKeywordResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |