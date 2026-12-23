# Prospect

## Overview

### Available Operations

* [createPropertyProspect](#createpropertyprospect) - Create a prospect
* [getPropertyProspect](#getpropertyprospect) - Retrieve a prospect
* [listPropertyProspects](#listpropertyprospects) - List all prospects
* [patchPropertyProspect](#patchpropertyprospect) - Update a prospect
* [removePropertyProspect](#removepropertyprospect) - Remove a prospect
* [updatePropertyProspect](#updatepropertyprospect) - Update a prospect

## createPropertyProspect

Creates a PropertyProspect. Provide the unified PropertyProspect fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyProspect.

### Example Usage

<!-- UsageSnippet language="php" operationID="createPropertyProspect" method="post" path="/property/{connection_id}/prospect" example="property_prospect" -->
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

$request = new Operations\CreatePropertyProspectRequest(
    propertyProspect: new Shared\PropertyProspect(
        createdAt: Utils\Utils::parseDateTime('2020-10-31T22:28:29.008Z'),
        currency: 'USD',
        desiredMoveInAt: Utils\Utils::parseDateTime('2024-01-28T11:44:15.995Z'),
        emails: [
            new Shared\PropertyEmail(
                email: 'kristian.howe@outlook.com',
                type: Shared\PropertyEmailType::Home,
            ),
        ],
        firstName: 'Kristian',
        id: 'faef2d8a-0d9b-4284-b071-e247157ad69a',
        lastName: 'Howe',
        maxRentAmount: 1113,
        metadata: [],
        name: 'Kristian Howe',
        source: 'Walk-in',
        status: Shared\PropertyProspectStatus::Leased,
        telephones: [
            new Shared\PropertyTelephone(
                telephone: '+12616412510',
                type: Shared\PropertyTelephoneType::Mobile,
            ),
        ],
        updatedAt: Utils\Utils::parseDateTime('2026-11-17T17:42:15.289Z'),
    ),
    connectionId: '<id>',
);

$response = $sdk->prospect->createPropertyProspect(
    request: $request
);

if ($response->propertyProspect !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\CreatePropertyProspectRequest](../../Models/Operations/CreatePropertyProspectRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\CreatePropertyProspectResponse](../../Models/Operations/CreatePropertyProspectResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getPropertyProspect

Retrieves a single PropertyProspect by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getPropertyProspect" method="get" path="/property/{connection_id}/prospect/{id}" -->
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

$request = new Operations\GetPropertyProspectRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->prospect->getPropertyProspect(
    request: $request
);

if ($response->propertyProspect !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\GetPropertyProspectRequest](../../Models/Operations/GetPropertyProspectRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\GetPropertyProspectResponse](../../Models/Operations/GetPropertyProspectResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listPropertyProspects

Returns a list of PropertyProspects. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listPropertyProspects" method="get" path="/property/{connection_id}/prospect" -->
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

$request = new Operations\ListPropertyProspectsRequest(
    connectionId: '<id>',
);

$response = $sdk->prospect->listPropertyProspects(
    request: $request
);

if ($response->propertyProspects !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `$request`                                                                                         | [Operations\ListPropertyProspectsRequest](../../Models/Operations/ListPropertyProspectsRequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |

### Response

**[?Operations\ListPropertyProspectsResponse](../../Models/Operations/ListPropertyProspectsResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchPropertyProspect

Updates the PropertyProspect identified by `id`. Provide the unified PropertyProspect fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchPropertyProspect" method="patch" path="/property/{connection_id}/prospect/{id}" example="property_prospect" -->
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

$request = new Operations\PatchPropertyProspectRequest(
    propertyProspect: new Shared\PropertyProspect(
        createdAt: Utils\Utils::parseDateTime('2020-10-31T22:28:29.008Z'),
        currency: 'USD',
        desiredMoveInAt: Utils\Utils::parseDateTime('2024-01-28T11:44:15.995Z'),
        emails: [
            new Shared\PropertyEmail(
                email: 'kristian.howe@outlook.com',
                type: Shared\PropertyEmailType::Home,
            ),
        ],
        firstName: 'Kristian',
        id: 'b89eb28f-7a13-4076-862b-b7d27922f04d',
        lastName: 'Howe',
        maxRentAmount: 1113,
        metadata: [],
        name: 'Kristian Howe',
        source: 'Walk-in',
        status: Shared\PropertyProspectStatus::Leased,
        telephones: [
            new Shared\PropertyTelephone(
                telephone: '+12616412510',
                type: Shared\PropertyTelephoneType::Mobile,
            ),
        ],
        updatedAt: Utils\Utils::parseDateTime('2026-11-17T17:42:15.297Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->prospect->patchPropertyProspect(
    request: $request
);

if ($response->propertyProspect !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `$request`                                                                                         | [Operations\PatchPropertyProspectRequest](../../Models/Operations/PatchPropertyProspectRequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |

### Response

**[?Operations\PatchPropertyProspectResponse](../../Models/Operations/PatchPropertyProspectResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## removePropertyProspect

Deletes the PropertyProspect identified by `id`.

### Example Usage

<!-- UsageSnippet language="php" operationID="removePropertyProspect" method="delete" path="/property/{connection_id}/prospect/{id}" -->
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

$request = new Operations\RemovePropertyProspectRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->prospect->removePropertyProspect(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\RemovePropertyProspectRequest](../../Models/Operations/RemovePropertyProspectRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\RemovePropertyProspectResponse](../../Models/Operations/RemovePropertyProspectResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updatePropertyProspect

Updates the PropertyProspect identified by `id`. Provide the unified PropertyProspect fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="updatePropertyProspect" method="put" path="/property/{connection_id}/prospect/{id}" example="property_prospect" -->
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

$request = new Operations\UpdatePropertyProspectRequest(
    propertyProspect: new Shared\PropertyProspect(
        createdAt: Utils\Utils::parseDateTime('2020-10-31T22:28:29.008Z'),
        currency: 'USD',
        desiredMoveInAt: Utils\Utils::parseDateTime('2024-01-28T11:44:15.995Z'),
        emails: [
            new Shared\PropertyEmail(
                email: 'kristian.howe@outlook.com',
                type: Shared\PropertyEmailType::Home,
            ),
        ],
        firstName: 'Kristian',
        id: 'b89eb28f-7a13-4076-862b-b7d27922f04d',
        lastName: 'Howe',
        maxRentAmount: 1113,
        metadata: [],
        name: 'Kristian Howe',
        source: 'Walk-in',
        status: Shared\PropertyProspectStatus::Leased,
        telephones: [
            new Shared\PropertyTelephone(
                telephone: '+12616412510',
                type: Shared\PropertyTelephoneType::Mobile,
            ),
        ],
        updatedAt: Utils\Utils::parseDateTime('2026-11-17T17:42:15.297Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->prospect->updatePropertyProspect(
    request: $request
);

if ($response->propertyProspect !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\UpdatePropertyProspectRequest](../../Models/Operations/UpdatePropertyProspectRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\UpdatePropertyProspectResponse](../../Models/Operations/UpdatePropertyProspectResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |