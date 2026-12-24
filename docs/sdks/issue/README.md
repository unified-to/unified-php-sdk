# Issue

## Overview

### Available Operations

* [createQmsIssue](#createqmsissue) - Create an issue
* [getQmsIssue](#getqmsissue) - Retrieve an issue
* [getUnifiedIssue](#getunifiedissue) - Retrieve support issue
* [listQmsIssues](#listqmsissues) - List all issues
* [listUnifiedIssues](#listunifiedissues) - List support issues
* [patchQmsIssue](#patchqmsissue) - Update an issue
* [updateQmsIssue](#updateqmsissue) - Update an issue

## createQmsIssue

Creates a QmsIssue. Provide the unified QmsIssue fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created QmsIssue.

### Example Usage

<!-- UsageSnippet language="php" operationID="createQmsIssue" method="post" path="/qms/{connection_id}/issue" example="qms_issue" -->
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

$request = new Operations\CreateQmsIssueRequest(
    qmsIssue: new Shared\QmsIssue(
        actionIds: [],
        affectedItems: [
            new Shared\QmsAffectedItem(
                partNumber: 'PRT-051260',
                quantity: 27,
                revision: 'B',
                serialNumber: 'SN-419784',
            ),
        ],
        changeIds: [],
        createdAt: Utils\Utils::parseDateTime('2020-06-10T05:10:42.904Z'),
        description: 'Contabesco convoco uxor avaritia volaticus dens casso.',
        dueAt: Utils\Utils::parseDateTime('2024-08-13T14:07:54.243Z'),
        fileIds: [],
        id: '3e98dcfe-d67c-40ea-a315-54b8073006a4',
        lifecycleState: 'In Progress',
        metadata: [],
        name: 'Labeling error on individual',
        number: 'CMP-5154',
        openedAt: Utils\Utils::parseDateTime('2024-08-03T08:46:04.214Z'),
        originalType: 'Customer Complaint',
        severity: Shared\Severity::Medium,
        source: Shared\QmsIssueSource::Customer,
        status: Shared\QmsIssueStatus::InProgress,
        type: Shared\QmsIssueType::Complaint,
        updatedAt: Utils\Utils::parseDateTime('2021-03-17T21:39:38.960Z'),
        url: 'https://edible-vicinity.com/',
    ),
    connectionId: '<id>',
);

$response = $sdk->issue->createQmsIssue(
    request: $request
);

if ($response->qmsIssue !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                            | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `$request`                                                                           | [Operations\CreateQmsIssueRequest](../../Models/Operations/CreateQmsIssueRequest.md) | :heavy_check_mark:                                                                   | The request object to use for the request.                                           |

### Response

**[?Operations\CreateQmsIssueResponse](../../Models/Operations/CreateQmsIssueResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getQmsIssue

Retrieves a single QmsIssue by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getQmsIssue" method="get" path="/qms/{connection_id}/issue/{id}" -->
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

$request = new Operations\GetQmsIssueRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->issue->getQmsIssue(
    request: $request
);

if ($response->qmsIssue !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                      | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `$request`                                                                     | [Operations\GetQmsIssueRequest](../../Models/Operations/GetQmsIssueRequest.md) | :heavy_check_mark:                                                             | The request object to use for the request.                                     |

### Response

**[?Operations\GetQmsIssueResponse](../../Models/Operations/GetQmsIssueResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getUnifiedIssue

Retrieve support issue

### Example Usage

<!-- UsageSnippet language="php" operationID="getUnifiedIssue" method="get" path="/unified/issue/{id}" -->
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

$request = new Operations\GetUnifiedIssueRequest(
    id: '<id>',
);

$response = $sdk->issue->getUnifiedIssue(
    request: $request
);

if ($response->issue !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `$request`                                                                             | [Operations\GetUnifiedIssueRequest](../../Models/Operations/GetUnifiedIssueRequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |

### Response

**[?Operations\GetUnifiedIssueResponse](../../Models/Operations/GetUnifiedIssueResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listQmsIssues

Returns a list of QmsIssues. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listQmsIssues" method="get" path="/qms/{connection_id}/issue" -->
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

$request = new Operations\ListQmsIssuesRequest(
    connectionId: '<id>',
);

$response = $sdk->issue->listQmsIssues(
    request: $request
);

if ($response->qmsIssues !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `$request`                                                                         | [Operations\ListQmsIssuesRequest](../../Models/Operations/ListQmsIssuesRequest.md) | :heavy_check_mark:                                                                 | The request object to use for the request.                                         |

### Response

**[?Operations\ListQmsIssuesResponse](../../Models/Operations/ListQmsIssuesResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listUnifiedIssues

List support issues

### Example Usage

<!-- UsageSnippet language="php" operationID="listUnifiedIssues" method="get" path="/unified/issue" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Unified\Unified_to;

$sdk = Unified_to\UnifiedTo::builder()
    ->setSecurity(
        '<YOUR_API_KEY_HERE>'
    )
    ->build();



$response = $sdk->issue->listUnifiedIssues(
    request: $request
);

if ($response->issues !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `$request`                                                                                 | [Operations\ListUnifiedIssuesRequest](../../Models/Operations/ListUnifiedIssuesRequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |

### Response

**[?Operations\ListUnifiedIssuesResponse](../../Models/Operations/ListUnifiedIssuesResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchQmsIssue

Updates the QmsIssue identified by `id`. Provide the unified QmsIssue fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchQmsIssue" method="patch" path="/qms/{connection_id}/issue/{id}" example="qms_issue" -->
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

$request = new Operations\PatchQmsIssueRequest(
    qmsIssue: new Shared\QmsIssue(
        actionIds: [],
        affectedItems: [
            new Shared\QmsAffectedItem(
                partNumber: 'PRT-051260',
                quantity: 27,
                revision: 'B',
                serialNumber: 'SN-419784',
            ),
        ],
        changeIds: [],
        createdAt: Utils\Utils::parseDateTime('2020-06-10T05:10:42.904Z'),
        description: 'Contabesco convoco uxor avaritia volaticus dens casso.',
        dueAt: Utils\Utils::parseDateTime('2024-08-13T14:07:54.247Z'),
        fileIds: [],
        id: 'ed75f652-83e5-4016-a2d4-5b43e7df6514',
        lifecycleState: 'In Progress',
        metadata: [],
        name: 'Labeling error on individual',
        number: 'CMP-5154',
        openedAt: Utils\Utils::parseDateTime('2024-08-03T08:46:04.218Z'),
        originalType: 'Customer Complaint',
        severity: Shared\Severity::Medium,
        source: Shared\QmsIssueSource::Customer,
        status: Shared\QmsIssueStatus::InProgress,
        type: Shared\QmsIssueType::Complaint,
        updatedAt: Utils\Utils::parseDateTime('2021-03-17T21:39:38.960Z'),
        url: 'https://edible-vicinity.com/',
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->issue->patchQmsIssue(
    request: $request
);

if ($response->qmsIssue !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `$request`                                                                         | [Operations\PatchQmsIssueRequest](../../Models/Operations/PatchQmsIssueRequest.md) | :heavy_check_mark:                                                                 | The request object to use for the request.                                         |

### Response

**[?Operations\PatchQmsIssueResponse](../../Models/Operations/PatchQmsIssueResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updateQmsIssue

Updates the QmsIssue identified by `id`. Provide the unified QmsIssue fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="updateQmsIssue" method="put" path="/qms/{connection_id}/issue/{id}" example="qms_issue" -->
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

$request = new Operations\UpdateQmsIssueRequest(
    qmsIssue: new Shared\QmsIssue(
        actionIds: [],
        affectedItems: [
            new Shared\QmsAffectedItem(
                partNumber: 'PRT-051260',
                quantity: 27,
                revision: 'B',
                serialNumber: 'SN-419784',
            ),
        ],
        changeIds: [],
        createdAt: Utils\Utils::parseDateTime('2020-06-10T05:10:42.904Z'),
        description: 'Contabesco convoco uxor avaritia volaticus dens casso.',
        dueAt: Utils\Utils::parseDateTime('2024-08-13T14:07:54.247Z'),
        fileIds: [],
        id: 'ed75f652-83e5-4016-a2d4-5b43e7df6514',
        lifecycleState: 'In Progress',
        metadata: [],
        name: 'Labeling error on individual',
        number: 'CMP-5154',
        openedAt: Utils\Utils::parseDateTime('2024-08-03T08:46:04.218Z'),
        originalType: 'Customer Complaint',
        severity: Shared\Severity::Medium,
        source: Shared\QmsIssueSource::Customer,
        status: Shared\QmsIssueStatus::InProgress,
        type: Shared\QmsIssueType::Complaint,
        updatedAt: Utils\Utils::parseDateTime('2021-03-17T21:39:38.960Z'),
        url: 'https://edible-vicinity.com/',
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->issue->updateQmsIssue(
    request: $request
);

if ($response->qmsIssue !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                            | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `$request`                                                                           | [Operations\UpdateQmsIssueRequest](../../Models/Operations/UpdateQmsIssueRequest.md) | :heavy_check_mark:                                                                   | The request object to use for the request.                                           |

### Response

**[?Operations\UpdateQmsIssueResponse](../../Models/Operations/UpdateQmsIssueResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |