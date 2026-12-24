# Building

## Overview

### Available Operations

* [createPropertyBuilding](#createpropertybuilding) - Create a building
* [getPropertyBuilding](#getpropertybuilding) - Retrieve a building
* [listPropertyBuildings](#listpropertybuildings) - List all buildings
* [patchPropertyBuilding](#patchpropertybuilding) - Update a building
* [removePropertyBuilding](#removepropertybuilding) - Remove a building
* [updatePropertyBuilding](#updatepropertybuilding) - Update a building

## createPropertyBuilding

Creates a PropertyBuilding. Provide the unified PropertyBuilding fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyBuilding.

### Example Usage

<!-- UsageSnippet language="php" operationID="createPropertyBuilding" method="post" path="/property/{connection_id}/building" example="property_building" -->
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

$request = new Operations\CreatePropertyBuildingRequest(
    propertyBuilding: new Shared\PropertyBuilding(
        address: new Shared\PropertyPropertyBuildingAddress(
            address1: '29067 West Street',
            city: 'West Noemy',
            country: 'United States',
            countryCode: 'US',
            postalCode: '72912-3359',
            region: 'Arkansas',
            regionCode: 'NJ',
        ),
        createdAt: Utils\Utils::parseDateTime('2023-05-07T18:53:59.761Z'),
        description: 'Auctus asporto deserunt uredo vae adsidue mollitia laboriosam temeritas cerno. Venustas maiores consectetur. Cito somnus provident.',
        emails: [
            new Shared\PropertyEmail(
                email: 'Nathan_Walter@gmail.com',
                type: Shared\PropertyEmailType::Work,
            ),
        ],
        id: '1ea70d06-05eb-4c7a-a242-4c3091fe9b69',
        imageUrls: [
            'https://picsum.photos/seed/iKwTH/3933/54',
        ],
        isActive: false,
        latitude: -57.9167,
        longitude: 167.1389,
        metadata: [],
        name: 'Murphy Ways Lofts',
        telephones: [
            new Shared\PropertyTelephone(
                telephone: '+19309710348',
                type: Shared\PropertyTelephoneType::Work,
            ),
        ],
        timezone: 'America/Los_Angeles',
        type: Shared\PropertyBuildingType::Student,
        unitCount: 132,
        updatedAt: Utils\Utils::parseDateTime('2026-10-08T13:58:14.865Z'),
        yearBuilt: 1963,
    ),
    connectionId: '<id>',
);

$response = $sdk->building->createPropertyBuilding(
    request: $request
);

if ($response->propertyBuilding !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\CreatePropertyBuildingRequest](../../Models/Operations/CreatePropertyBuildingRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\CreatePropertyBuildingResponse](../../Models/Operations/CreatePropertyBuildingResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getPropertyBuilding

Retrieves a single PropertyBuilding by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getPropertyBuilding" method="get" path="/property/{connection_id}/building/{id}" -->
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

$request = new Operations\GetPropertyBuildingRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->building->getPropertyBuilding(
    request: $request
);

if ($response->propertyBuilding !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\GetPropertyBuildingRequest](../../Models/Operations/GetPropertyBuildingRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\GetPropertyBuildingResponse](../../Models/Operations/GetPropertyBuildingResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listPropertyBuildings

Returns a list of PropertyBuildings. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listPropertyBuildings" method="get" path="/property/{connection_id}/building" -->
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

$request = new Operations\ListPropertyBuildingsRequest(
    connectionId: '<id>',
);

$response = $sdk->building->listPropertyBuildings(
    request: $request
);

if ($response->propertyBuildings !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `$request`                                                                                         | [Operations\ListPropertyBuildingsRequest](../../Models/Operations/ListPropertyBuildingsRequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |

### Response

**[?Operations\ListPropertyBuildingsResponse](../../Models/Operations/ListPropertyBuildingsResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchPropertyBuilding

Updates the PropertyBuilding identified by `id`. Provide the unified PropertyBuilding fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchPropertyBuilding" method="patch" path="/property/{connection_id}/building/{id}" example="property_building" -->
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

$request = new Operations\PatchPropertyBuildingRequest(
    propertyBuilding: new Shared\PropertyBuilding(
        address: new Shared\PropertyPropertyBuildingAddress(
            address1: '29067 West Street',
            city: 'West Noemy',
            country: 'United States',
            countryCode: 'US',
            postalCode: '72912-3359',
            region: 'Arkansas',
            regionCode: 'NJ',
        ),
        createdAt: Utils\Utils::parseDateTime('2023-05-07T18:53:59.761Z'),
        description: 'Auctus asporto deserunt uredo vae adsidue mollitia laboriosam temeritas cerno. Venustas maiores consectetur. Cito somnus provident.',
        emails: [
            new Shared\PropertyEmail(
                email: 'Nathan_Walter@gmail.com',
                type: Shared\PropertyEmailType::Work,
            ),
        ],
        id: '0d2cada6-ac99-4ef4-bb45-0e2a2960eb6a',
        imageUrls: [
            'https://picsum.photos/seed/iKwTH/3933/54',
        ],
        isActive: false,
        latitude: -57.9167,
        longitude: 167.1389,
        metadata: [],
        name: 'Murphy Ways Lofts',
        telephones: [
            new Shared\PropertyTelephone(
                telephone: '+19309710348',
                type: Shared\PropertyTelephoneType::Work,
            ),
        ],
        timezone: 'America/Los_Angeles',
        type: Shared\PropertyBuildingType::Student,
        unitCount: 132,
        updatedAt: Utils\Utils::parseDateTime('2026-10-08T13:58:14.871Z'),
        yearBuilt: 1963,
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->building->patchPropertyBuilding(
    request: $request
);

if ($response->propertyBuilding !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `$request`                                                                                         | [Operations\PatchPropertyBuildingRequest](../../Models/Operations/PatchPropertyBuildingRequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |

### Response

**[?Operations\PatchPropertyBuildingResponse](../../Models/Operations/PatchPropertyBuildingResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## removePropertyBuilding

Deletes the PropertyBuilding identified by `id`.

### Example Usage

<!-- UsageSnippet language="php" operationID="removePropertyBuilding" method="delete" path="/property/{connection_id}/building/{id}" -->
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

$request = new Operations\RemovePropertyBuildingRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->building->removePropertyBuilding(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\RemovePropertyBuildingRequest](../../Models/Operations/RemovePropertyBuildingRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\RemovePropertyBuildingResponse](../../Models/Operations/RemovePropertyBuildingResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updatePropertyBuilding

Updates the PropertyBuilding identified by `id`. Provide the unified PropertyBuilding fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="updatePropertyBuilding" method="put" path="/property/{connection_id}/building/{id}" example="property_building" -->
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

$request = new Operations\UpdatePropertyBuildingRequest(
    propertyBuilding: new Shared\PropertyBuilding(
        address: new Shared\PropertyPropertyBuildingAddress(
            address1: '29067 West Street',
            city: 'West Noemy',
            country: 'United States',
            countryCode: 'US',
            postalCode: '72912-3359',
            region: 'Arkansas',
            regionCode: 'NJ',
        ),
        createdAt: Utils\Utils::parseDateTime('2023-05-07T18:53:59.761Z'),
        description: 'Auctus asporto deserunt uredo vae adsidue mollitia laboriosam temeritas cerno. Venustas maiores consectetur. Cito somnus provident.',
        emails: [
            new Shared\PropertyEmail(
                email: 'Nathan_Walter@gmail.com',
                type: Shared\PropertyEmailType::Work,
            ),
        ],
        id: '0d2cada6-ac99-4ef4-bb45-0e2a2960eb6a',
        imageUrls: [
            'https://picsum.photos/seed/iKwTH/3933/54',
        ],
        isActive: false,
        latitude: -57.9167,
        longitude: 167.1389,
        metadata: [],
        name: 'Murphy Ways Lofts',
        telephones: [
            new Shared\PropertyTelephone(
                telephone: '+19309710348',
                type: Shared\PropertyTelephoneType::Work,
            ),
        ],
        timezone: 'America/Los_Angeles',
        type: Shared\PropertyBuildingType::Student,
        unitCount: 132,
        updatedAt: Utils\Utils::parseDateTime('2026-10-08T13:58:14.871Z'),
        yearBuilt: 1963,
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->building->updatePropertyBuilding(
    request: $request
);

if ($response->propertyBuilding !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\UpdatePropertyBuildingRequest](../../Models/Operations/UpdatePropertyBuildingRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\UpdatePropertyBuildingResponse](../../Models/Operations/UpdatePropertyBuildingResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |