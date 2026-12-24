# Resident

## Overview

### Available Operations

* [createPropertyResident](#createpropertyresident) - Create a resident
* [getPropertyResident](#getpropertyresident) - Retrieve a resident
* [listPropertyResidents](#listpropertyresidents) - List all residents
* [patchPropertyResident](#patchpropertyresident) - Update a resident
* [removePropertyResident](#removepropertyresident) - Remove a resident
* [updatePropertyResident](#updatepropertyresident) - Update a resident

## createPropertyResident

Creates a PropertyResident. Provide the unified PropertyResident fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyResident.

### Example Usage

<!-- UsageSnippet language="php" operationID="createPropertyResident" method="post" path="/property/{connection_id}/resident" example="property_resident" -->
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

$request = new Operations\CreatePropertyResidentRequest(
    propertyResident: new Shared\PropertyResident(
        balanceAmount: 1150,
        createdAt: Utils\Utils::parseDateTime('2020-07-09T03:49:17.269Z'),
        currency: 'USD',
        emails: [
            new Shared\PropertyEmail(
                email: 'sallie.daniel@hotmail.com',
                type: Shared\PropertyEmailType::Home,
            ),
        ],
        firstName: 'Sallie',
        id: '186b37e5-b031-4515-81cf-688dded3db54',
        lastName: 'Daniel',
        metadata: [],
        moveInAt: Utils\Utils::parseDateTime('2022-12-15T17:17:10.101Z'),
        name: 'Sallie Daniel',
        notes: 'Ait canto arguo optio ventus adiuvo odio abeo.',
        status: Shared\PropertyResidentStatus::Other,
        telephones: [
            new Shared\PropertyTelephone(
                telephone: '+13365370073',
                type: Shared\PropertyTelephoneType::Mobile,
            ),
        ],
        type: Shared\PropertyResidentType::CoResident,
        updatedAt: Utils\Utils::parseDateTime('2022-01-01T21:33:48.928Z'),
    ),
    connectionId: '<id>',
);

$response = $sdk->resident->createPropertyResident(
    request: $request
);

if ($response->propertyResident !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\CreatePropertyResidentRequest](../../Models/Operations/CreatePropertyResidentRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\CreatePropertyResidentResponse](../../Models/Operations/CreatePropertyResidentResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getPropertyResident

Retrieves a single PropertyResident by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getPropertyResident" method="get" path="/property/{connection_id}/resident/{id}" -->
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

$request = new Operations\GetPropertyResidentRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->resident->getPropertyResident(
    request: $request
);

if ($response->propertyResident !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\GetPropertyResidentRequest](../../Models/Operations/GetPropertyResidentRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\GetPropertyResidentResponse](../../Models/Operations/GetPropertyResidentResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listPropertyResidents

Returns a list of PropertyResidents. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listPropertyResidents" method="get" path="/property/{connection_id}/resident" -->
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

$request = new Operations\ListPropertyResidentsRequest(
    connectionId: '<id>',
);

$response = $sdk->resident->listPropertyResidents(
    request: $request
);

if ($response->propertyResidents !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `$request`                                                                                         | [Operations\ListPropertyResidentsRequest](../../Models/Operations/ListPropertyResidentsRequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |

### Response

**[?Operations\ListPropertyResidentsResponse](../../Models/Operations/ListPropertyResidentsResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchPropertyResident

Updates the PropertyResident identified by `id`. Provide the unified PropertyResident fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchPropertyResident" method="patch" path="/property/{connection_id}/resident/{id}" example="property_resident" -->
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

$request = new Operations\PatchPropertyResidentRequest(
    propertyResident: new Shared\PropertyResident(
        balanceAmount: 1150,
        createdAt: Utils\Utils::parseDateTime('2020-07-09T03:49:17.269Z'),
        currency: 'USD',
        emails: [
            new Shared\PropertyEmail(
                email: 'sallie.daniel@hotmail.com',
                type: Shared\PropertyEmailType::Home,
            ),
        ],
        firstName: 'Sallie',
        id: '77f57c98-8cc9-4210-b587-435eacde5fff',
        lastName: 'Daniel',
        metadata: [],
        moveInAt: Utils\Utils::parseDateTime('2022-12-15T17:17:10.101Z'),
        name: 'Sallie Daniel',
        notes: 'Ait canto arguo optio ventus adiuvo odio abeo.',
        status: Shared\PropertyResidentStatus::Other,
        telephones: [
            new Shared\PropertyTelephone(
                telephone: '+13365370073',
                type: Shared\PropertyTelephoneType::Mobile,
            ),
        ],
        type: Shared\PropertyResidentType::CoResident,
        updatedAt: Utils\Utils::parseDateTime('2022-01-01T21:33:48.929Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->resident->patchPropertyResident(
    request: $request
);

if ($response->propertyResident !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `$request`                                                                                         | [Operations\PatchPropertyResidentRequest](../../Models/Operations/PatchPropertyResidentRequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |

### Response

**[?Operations\PatchPropertyResidentResponse](../../Models/Operations/PatchPropertyResidentResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## removePropertyResident

Deletes the PropertyResident identified by `id`.

### Example Usage

<!-- UsageSnippet language="php" operationID="removePropertyResident" method="delete" path="/property/{connection_id}/resident/{id}" -->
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

$request = new Operations\RemovePropertyResidentRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->resident->removePropertyResident(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\RemovePropertyResidentRequest](../../Models/Operations/RemovePropertyResidentRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\RemovePropertyResidentResponse](../../Models/Operations/RemovePropertyResidentResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updatePropertyResident

Updates the PropertyResident identified by `id`. Provide the unified PropertyResident fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="updatePropertyResident" method="put" path="/property/{connection_id}/resident/{id}" example="property_resident" -->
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

$request = new Operations\UpdatePropertyResidentRequest(
    propertyResident: new Shared\PropertyResident(
        balanceAmount: 1150,
        createdAt: Utils\Utils::parseDateTime('2020-07-09T03:49:17.269Z'),
        currency: 'USD',
        emails: [
            new Shared\PropertyEmail(
                email: 'sallie.daniel@hotmail.com',
                type: Shared\PropertyEmailType::Home,
            ),
        ],
        firstName: 'Sallie',
        id: '77f57c98-8cc9-4210-b587-435eacde5fff',
        lastName: 'Daniel',
        metadata: [],
        moveInAt: Utils\Utils::parseDateTime('2022-12-15T17:17:10.101Z'),
        name: 'Sallie Daniel',
        notes: 'Ait canto arguo optio ventus adiuvo odio abeo.',
        status: Shared\PropertyResidentStatus::Other,
        telephones: [
            new Shared\PropertyTelephone(
                telephone: '+13365370073',
                type: Shared\PropertyTelephoneType::Mobile,
            ),
        ],
        type: Shared\PropertyResidentType::CoResident,
        updatedAt: Utils\Utils::parseDateTime('2022-01-01T21:33:48.929Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->resident->updatePropertyResident(
    request: $request
);

if ($response->propertyResident !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\UpdatePropertyResidentRequest](../../Models/Operations/UpdatePropertyResidentRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\UpdatePropertyResidentResponse](../../Models/Operations/UpdatePropertyResidentResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |