# Unit

## Overview

### Available Operations

* [createPropertyUnit](#createpropertyunit) - Create an unit
* [getPropertyUnit](#getpropertyunit) - Retrieve an unit
* [listPropertyUnits](#listpropertyunits) - List all units
* [patchPropertyUnit](#patchpropertyunit) - Update an unit
* [removePropertyUnit](#removepropertyunit) - Remove an unit
* [updatePropertyUnit](#updatepropertyunit) - Update an unit

## createPropertyUnit

Creates a PropertyUnit. Provide the unified PropertyUnit fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyUnit.

### Example Usage

<!-- UsageSnippet language="php" operationID="createPropertyUnit" method="post" path="/property/{connection_id}/unit" example="property_unit" -->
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

$request = new Operations\CreatePropertyUnitRequest(
    propertyUnit: new Shared\PropertyUnit(
        amenities: [
            'Dishwasher',
            'In-unit laundry',
            'Balcony',
        ],
        bathrooms: 3,
        bedrooms: 2,
        createdAt: Utils\Utils::parseDateTime('2022-05-30T23:01:41.452Z'),
        currency: 'USD',
        description: 'Conqueror optio vix fuga voveo.',
        floor: '2',
        id: '78e886ff-4291-49f1-b209-0f5d51028826',
        imageUrls: [],
        isAvailable: false,
        marketRentAmount: 3829,
        metadata: [],
        name: '1946',
        squareFeet: 598,
        status: Shared\PropertyUnitStatus::Unavailable,
        updatedAt: Utils\Utils::parseDateTime('2026-04-29T11:39:27.216Z'),
    ),
    connectionId: '<id>',
);

$response = $sdk->unit->createPropertyUnit(
    request: $request
);

if ($response->propertyUnit !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `$request`                                                                                   | [Operations\CreatePropertyUnitRequest](../../Models/Operations/CreatePropertyUnitRequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |

### Response

**[?Operations\CreatePropertyUnitResponse](../../Models/Operations/CreatePropertyUnitResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getPropertyUnit

Retrieves a single PropertyUnit by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getPropertyUnit" method="get" path="/property/{connection_id}/unit/{id}" -->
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

$request = new Operations\GetPropertyUnitRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->unit->getPropertyUnit(
    request: $request
);

if ($response->propertyUnit !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `$request`                                                                             | [Operations\GetPropertyUnitRequest](../../Models/Operations/GetPropertyUnitRequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |

### Response

**[?Operations\GetPropertyUnitResponse](../../Models/Operations/GetPropertyUnitResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listPropertyUnits

Returns a list of PropertyUnits. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listPropertyUnits" method="get" path="/property/{connection_id}/unit" -->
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

$request = new Operations\ListPropertyUnitsRequest(
    connectionId: '<id>',
);

$response = $sdk->unit->listPropertyUnits(
    request: $request
);

if ($response->propertyUnits !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `$request`                                                                                 | [Operations\ListPropertyUnitsRequest](../../Models/Operations/ListPropertyUnitsRequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |

### Response

**[?Operations\ListPropertyUnitsResponse](../../Models/Operations/ListPropertyUnitsResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchPropertyUnit

Updates the PropertyUnit identified by `id`. Provide the unified PropertyUnit fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchPropertyUnit" method="patch" path="/property/{connection_id}/unit/{id}" example="property_unit" -->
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

$request = new Operations\PatchPropertyUnitRequest(
    propertyUnit: new Shared\PropertyUnit(
        amenities: [
            'Dishwasher',
            'In-unit laundry',
            'Balcony',
        ],
        bathrooms: 3,
        bedrooms: 2,
        createdAt: Utils\Utils::parseDateTime('2022-05-30T23:01:41.452Z'),
        currency: 'USD',
        description: 'Conqueror optio vix fuga voveo.',
        floor: '2',
        id: '7cd27031-0132-4b03-9cbf-58fd7d4b8cf0',
        imageUrls: [],
        isAvailable: false,
        marketRentAmount: 3829,
        metadata: [],
        name: '1946',
        squareFeet: 598,
        status: Shared\PropertyUnitStatus::Unavailable,
        updatedAt: Utils\Utils::parseDateTime('2026-04-29T11:39:27.225Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->unit->patchPropertyUnit(
    request: $request
);

if ($response->propertyUnit !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `$request`                                                                                 | [Operations\PatchPropertyUnitRequest](../../Models/Operations/PatchPropertyUnitRequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |

### Response

**[?Operations\PatchPropertyUnitResponse](../../Models/Operations/PatchPropertyUnitResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## removePropertyUnit

Deletes the PropertyUnit identified by `id`.

### Example Usage

<!-- UsageSnippet language="php" operationID="removePropertyUnit" method="delete" path="/property/{connection_id}/unit/{id}" -->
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

$request = new Operations\RemovePropertyUnitRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->unit->removePropertyUnit(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `$request`                                                                                   | [Operations\RemovePropertyUnitRequest](../../Models/Operations/RemovePropertyUnitRequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |

### Response

**[?Operations\RemovePropertyUnitResponse](../../Models/Operations/RemovePropertyUnitResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updatePropertyUnit

Updates the PropertyUnit identified by `id`. Provide the unified PropertyUnit fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="updatePropertyUnit" method="put" path="/property/{connection_id}/unit/{id}" example="property_unit" -->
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

$request = new Operations\UpdatePropertyUnitRequest(
    propertyUnit: new Shared\PropertyUnit(
        amenities: [
            'Dishwasher',
            'In-unit laundry',
            'Balcony',
        ],
        bathrooms: 3,
        bedrooms: 2,
        createdAt: Utils\Utils::parseDateTime('2022-05-30T23:01:41.452Z'),
        currency: 'USD',
        description: 'Conqueror optio vix fuga voveo.',
        floor: '2',
        id: '7cd27031-0132-4b03-9cbf-58fd7d4b8cf0',
        imageUrls: [],
        isAvailable: false,
        marketRentAmount: 3829,
        metadata: [],
        name: '1946',
        squareFeet: 598,
        status: Shared\PropertyUnitStatus::Unavailable,
        updatedAt: Utils\Utils::parseDateTime('2026-04-29T11:39:27.225Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->unit->updatePropertyUnit(
    request: $request
);

if ($response->propertyUnit !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `$request`                                                                                   | [Operations\UpdatePropertyUnitRequest](../../Models/Operations/UpdatePropertyUnitRequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |

### Response

**[?Operations\UpdatePropertyUnitResponse](../../Models/Operations/UpdatePropertyUnitResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |