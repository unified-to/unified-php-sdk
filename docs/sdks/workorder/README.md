# Workorder

## Overview

### Available Operations

* [createPropertyWorkorder](#createpropertyworkorder) - Create a workorder
* [getPropertyWorkorder](#getpropertyworkorder) - Retrieve a workorder
* [listPropertyWorkorders](#listpropertyworkorders) - List all workorders
* [patchPropertyWorkorder](#patchpropertyworkorder) - Update a workorder
* [removePropertyWorkorder](#removepropertyworkorder) - Remove a workorder
* [updatePropertyWorkorder](#updatepropertyworkorder) - Update a workorder

## createPropertyWorkorder

Creates a PropertyWorkorder. Provide the unified PropertyWorkorder fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyWorkorder.

### Example Usage

<!-- UsageSnippet language="php" operationID="createPropertyWorkorder" method="post" path="/property/{connection_id}/workorder" example="property_workorder" -->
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

$request = new Operations\CreatePropertyWorkorderRequest(
    propertyWorkorder: new Shared\PropertyWorkorder(
        category: 'General',
        completedAt: Utils\Utils::parseDateTime('2021-12-17T02:01:33.368Z'),
        costAmount: 1363,
        createdAt: Utils\Utils::parseDateTime('2020-02-29T13:01:14.602Z'),
        currency: 'USD',
        description: 'Substantia confido accommodo verumtamen valetudo numquam.',
        dueAt: Utils\Utils::parseDateTime('2024-01-05T21:50:39.334Z'),
        id: '7a6bf3a7-7577-4f74-897e-e6a01cd65736',
        isEntryPermitted: false,
        metadata: [],
        name: 'Broken dishwasher',
        priority: Shared\Priority::High,
        scheduledAt: Utils\Utils::parseDateTime('2024-01-02T03:43:37.840Z'),
        status: Shared\PropertyWorkorderStatus::Completed,
        updatedAt: Utils\Utils::parseDateTime('2020-11-29T15:37:04.378Z'),
    ),
    connectionId: '<id>',
);

$response = $sdk->workorder->createPropertyWorkorder(
    request: $request
);

if ($response->propertyWorkorder !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `$request`                                                                                             | [Operations\CreatePropertyWorkorderRequest](../../Models/Operations/CreatePropertyWorkorderRequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |

### Response

**[?Operations\CreatePropertyWorkorderResponse](../../Models/Operations/CreatePropertyWorkorderResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getPropertyWorkorder

Retrieves a single PropertyWorkorder by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getPropertyWorkorder" method="get" path="/property/{connection_id}/workorder/{id}" -->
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

$request = new Operations\GetPropertyWorkorderRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->workorder->getPropertyWorkorder(
    request: $request
);

if ($response->propertyWorkorder !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `$request`                                                                                       | [Operations\GetPropertyWorkorderRequest](../../Models/Operations/GetPropertyWorkorderRequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |

### Response

**[?Operations\GetPropertyWorkorderResponse](../../Models/Operations/GetPropertyWorkorderResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listPropertyWorkorders

Returns a list of PropertyWorkorders. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listPropertyWorkorders" method="get" path="/property/{connection_id}/workorder" -->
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

$request = new Operations\ListPropertyWorkordersRequest(
    connectionId: '<id>',
);

$response = $sdk->workorder->listPropertyWorkorders(
    request: $request
);

if ($response->propertyWorkorders !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\ListPropertyWorkordersRequest](../../Models/Operations/ListPropertyWorkordersRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\ListPropertyWorkordersResponse](../../Models/Operations/ListPropertyWorkordersResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchPropertyWorkorder

Updates the PropertyWorkorder identified by `id`. Provide the unified PropertyWorkorder fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchPropertyWorkorder" method="patch" path="/property/{connection_id}/workorder/{id}" example="property_workorder" -->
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

$request = new Operations\PatchPropertyWorkorderRequest(
    propertyWorkorder: new Shared\PropertyWorkorder(
        category: 'General',
        completedAt: Utils\Utils::parseDateTime('2021-12-17T02:01:33.369Z'),
        costAmount: 1363,
        createdAt: Utils\Utils::parseDateTime('2020-02-29T13:01:14.602Z'),
        currency: 'USD',
        description: 'Substantia confido accommodo verumtamen valetudo numquam.',
        dueAt: Utils\Utils::parseDateTime('2024-01-05T21:50:39.334Z'),
        id: '10bdc378-b215-44b7-917d-dffc5abf82ad',
        isEntryPermitted: false,
        metadata: [],
        name: 'Broken dishwasher',
        priority: Shared\Priority::High,
        scheduledAt: Utils\Utils::parseDateTime('2024-01-02T03:43:37.840Z'),
        status: Shared\PropertyWorkorderStatus::Completed,
        updatedAt: Utils\Utils::parseDateTime('2020-11-29T15:37:04.378Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->workorder->patchPropertyWorkorder(
    request: $request
);

if ($response->propertyWorkorder !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\PatchPropertyWorkorderRequest](../../Models/Operations/PatchPropertyWorkorderRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\PatchPropertyWorkorderResponse](../../Models/Operations/PatchPropertyWorkorderResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## removePropertyWorkorder

Deletes the PropertyWorkorder identified by `id`.

### Example Usage

<!-- UsageSnippet language="php" operationID="removePropertyWorkorder" method="delete" path="/property/{connection_id}/workorder/{id}" -->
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

$request = new Operations\RemovePropertyWorkorderRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->workorder->removePropertyWorkorder(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `$request`                                                                                             | [Operations\RemovePropertyWorkorderRequest](../../Models/Operations/RemovePropertyWorkorderRequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |

### Response

**[?Operations\RemovePropertyWorkorderResponse](../../Models/Operations/RemovePropertyWorkorderResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updatePropertyWorkorder

Updates the PropertyWorkorder identified by `id`. Provide the unified PropertyWorkorder fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="updatePropertyWorkorder" method="put" path="/property/{connection_id}/workorder/{id}" example="property_workorder" -->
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

$request = new Operations\UpdatePropertyWorkorderRequest(
    propertyWorkorder: new Shared\PropertyWorkorder(
        category: 'General',
        completedAt: Utils\Utils::parseDateTime('2021-12-17T02:01:33.369Z'),
        costAmount: 1363,
        createdAt: Utils\Utils::parseDateTime('2020-02-29T13:01:14.602Z'),
        currency: 'USD',
        description: 'Substantia confido accommodo verumtamen valetudo numquam.',
        dueAt: Utils\Utils::parseDateTime('2024-01-05T21:50:39.334Z'),
        id: '10bdc378-b215-44b7-917d-dffc5abf82ad',
        isEntryPermitted: false,
        metadata: [],
        name: 'Broken dishwasher',
        priority: Shared\Priority::High,
        scheduledAt: Utils\Utils::parseDateTime('2024-01-02T03:43:37.840Z'),
        status: Shared\PropertyWorkorderStatus::Completed,
        updatedAt: Utils\Utils::parseDateTime('2020-11-29T15:37:04.378Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->workorder->updatePropertyWorkorder(
    request: $request
);

if ($response->propertyWorkorder !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `$request`                                                                                             | [Operations\UpdatePropertyWorkorderRequest](../../Models/Operations/UpdatePropertyWorkorderRequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |

### Response

**[?Operations\UpdatePropertyWorkorderResponse](../../Models/Operations/UpdatePropertyWorkorderResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |