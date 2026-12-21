# Lease

## Overview

### Available Operations

* [createPropertyLease](#createpropertylease) - Create a lease
* [getPropertyLease](#getpropertylease) - Retrieve a lease
* [listPropertyLeases](#listpropertyleases) - List all leases
* [patchPropertyLease](#patchpropertylease) - Update a lease
* [removePropertyLease](#removepropertylease) - Remove a lease
* [updatePropertyLease](#updatepropertylease) - Update a lease

## createPropertyLease

Creates a PropertyLease. Provide the unified PropertyLease fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyLease.

### Example Usage

<!-- UsageSnippet language="php" operationID="createPropertyLease" method="post" path="/property/{connection_id}/lease" example="property_lease" -->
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

$request = new Operations\CreatePropertyLeaseRequest(
    propertyLease: new Shared\PropertyLease(
        balanceAmount: 0,
        createdAt: Utils\Utils::parseDateTime('2023-06-18T17:26:45.443Z'),
        currency: 'USD',
        endAt: Utils\Utils::parseDateTime('2023-10-11T17:49:50.467Z'),
        id: 'f0f95c62-92ee-4a2d-b3f9-4e01b0bd8d06',
        isMonthToMonth: true,
        metadata: [],
        moveInAt: Utils\Utils::parseDateTime('2022-10-11T17:49:50.467Z'),
        notes: 'Ascisco aliquam vulariter brevis amissio.',
        rentAmount: 974,
        startAt: Utils\Utils::parseDateTime('2022-10-11T17:49:50.467Z'),
        status: Shared\PropertyLeaseStatus::Active,
        updatedAt: Utils\Utils::parseDateTime('2024-01-26T20:04:56.611Z'),
    ),
    connectionId: '<id>',
);

$response = $sdk->lease->createPropertyLease(
    request: $request
);

if ($response->propertyLease !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\CreatePropertyLeaseRequest](../../Models/Operations/CreatePropertyLeaseRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\CreatePropertyLeaseResponse](../../Models/Operations/CreatePropertyLeaseResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getPropertyLease

Retrieves a single PropertyLease by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getPropertyLease" method="get" path="/property/{connection_id}/lease/{id}" -->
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

$request = new Operations\GetPropertyLeaseRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->lease->getPropertyLease(
    request: $request
);

if ($response->propertyLease !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `$request`                                                                               | [Operations\GetPropertyLeaseRequest](../../Models/Operations/GetPropertyLeaseRequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |

### Response

**[?Operations\GetPropertyLeaseResponse](../../Models/Operations/GetPropertyLeaseResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listPropertyLeases

Returns a list of PropertyLeases. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listPropertyLeases" method="get" path="/property/{connection_id}/lease" -->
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

$request = new Operations\ListPropertyLeasesRequest(
    connectionId: '<id>',
);

$response = $sdk->lease->listPropertyLeases(
    request: $request
);

if ($response->propertyLeases !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `$request`                                                                                   | [Operations\ListPropertyLeasesRequest](../../Models/Operations/ListPropertyLeasesRequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |

### Response

**[?Operations\ListPropertyLeasesResponse](../../Models/Operations/ListPropertyLeasesResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchPropertyLease

Updates the PropertyLease identified by `id`. Provide the unified PropertyLease fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchPropertyLease" method="patch" path="/property/{connection_id}/lease/{id}" example="property_lease" -->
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

$request = new Operations\PatchPropertyLeaseRequest(
    propertyLease: new Shared\PropertyLease(
        balanceAmount: 0,
        createdAt: Utils\Utils::parseDateTime('2023-06-18T17:26:45.443Z'),
        currency: 'USD',
        endAt: Utils\Utils::parseDateTime('2023-10-11T17:49:50.467Z'),
        id: '1908cf4b-1e80-475c-a060-dbe43d7d9860',
        isMonthToMonth: true,
        metadata: [],
        moveInAt: Utils\Utils::parseDateTime('2022-10-11T17:49:50.467Z'),
        notes: 'Ascisco aliquam vulariter brevis amissio.',
        rentAmount: 974,
        startAt: Utils\Utils::parseDateTime('2022-10-11T17:49:50.467Z'),
        status: Shared\PropertyLeaseStatus::Active,
        updatedAt: Utils\Utils::parseDateTime('2024-01-26T20:04:56.612Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->lease->patchPropertyLease(
    request: $request
);

if ($response->propertyLease !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `$request`                                                                                   | [Operations\PatchPropertyLeaseRequest](../../Models/Operations/PatchPropertyLeaseRequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |

### Response

**[?Operations\PatchPropertyLeaseResponse](../../Models/Operations/PatchPropertyLeaseResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## removePropertyLease

Deletes the PropertyLease identified by `id`.

### Example Usage

<!-- UsageSnippet language="php" operationID="removePropertyLease" method="delete" path="/property/{connection_id}/lease/{id}" -->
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

$request = new Operations\RemovePropertyLeaseRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->lease->removePropertyLease(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\RemovePropertyLeaseRequest](../../Models/Operations/RemovePropertyLeaseRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\RemovePropertyLeaseResponse](../../Models/Operations/RemovePropertyLeaseResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updatePropertyLease

Updates the PropertyLease identified by `id`. Provide the unified PropertyLease fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="updatePropertyLease" method="put" path="/property/{connection_id}/lease/{id}" example="property_lease" -->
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

$request = new Operations\UpdatePropertyLeaseRequest(
    propertyLease: new Shared\PropertyLease(
        balanceAmount: 0,
        createdAt: Utils\Utils::parseDateTime('2023-06-18T17:26:45.443Z'),
        currency: 'USD',
        endAt: Utils\Utils::parseDateTime('2023-10-11T17:49:50.467Z'),
        id: '1908cf4b-1e80-475c-a060-dbe43d7d9860',
        isMonthToMonth: true,
        metadata: [],
        moveInAt: Utils\Utils::parseDateTime('2022-10-11T17:49:50.467Z'),
        notes: 'Ascisco aliquam vulariter brevis amissio.',
        rentAmount: 974,
        startAt: Utils\Utils::parseDateTime('2022-10-11T17:49:50.467Z'),
        status: Shared\PropertyLeaseStatus::Active,
        updatedAt: Utils\Utils::parseDateTime('2024-01-26T20:04:56.612Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->lease->updatePropertyLease(
    request: $request
);

if ($response->propertyLease !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\UpdatePropertyLeaseRequest](../../Models/Operations/UpdatePropertyLeaseRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\UpdatePropertyLeaseResponse](../../Models/Operations/UpdatePropertyLeaseResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |