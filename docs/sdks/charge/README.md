# Charge

## Overview

### Available Operations

* [createPropertyCharge](#createpropertycharge) - Create a charge
* [getPropertyCharge](#getpropertycharge) - Retrieve a charge
* [listPropertyCharges](#listpropertycharges) - List all charges
* [patchPropertyCharge](#patchpropertycharge) - Update a charge
* [removePropertyCharge](#removepropertycharge) - Remove a charge
* [updatePropertyCharge](#updatepropertycharge) - Update a charge

## createPropertyCharge

Creates a PropertyCharge. Provide the unified PropertyCharge fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyCharge.

### Example Usage

<!-- UsageSnippet language="php" operationID="createPropertyCharge" method="post" path="/property/{connection_id}/charge" example="property_charge" -->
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

$request = new Operations\CreatePropertyChargeRequest(
    propertyCharge: new Shared\PropertyCharge(
        balanceAmount: 2174,
        createdAt: Utils\Utils::parseDateTime('2020-02-13T15:06:35.052Z'),
        currency: 'USD',
        dueAt: Utils\Utils::parseDateTime('2023-06-13T08:54:02.758Z'),
        id: '3e09b4b1-f95e-4fbb-86d7-0d5fb7a0c024',
        isRecurring: true,
        metadata: [],
        name: 'Rent',
        postedAt: Utils\Utils::parseDateTime('2023-06-13T08:54:02.758Z'),
        totalAmount: 2174,
        type: Shared\PropertyChargeType::Rent,
        updatedAt: Utils\Utils::parseDateTime('2021-08-09T08:35:53.302Z'),
    ),
    connectionId: '<id>',
);

$response = $sdk->charge->createPropertyCharge(
    request: $request
);

if ($response->propertyCharge !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `$request`                                                                                       | [Operations\CreatePropertyChargeRequest](../../Models/Operations/CreatePropertyChargeRequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |

### Response

**[?Operations\CreatePropertyChargeResponse](../../Models/Operations/CreatePropertyChargeResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getPropertyCharge

Retrieves a single PropertyCharge by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getPropertyCharge" method="get" path="/property/{connection_id}/charge/{id}" -->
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

$request = new Operations\GetPropertyChargeRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->charge->getPropertyCharge(
    request: $request
);

if ($response->propertyCharge !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `$request`                                                                                 | [Operations\GetPropertyChargeRequest](../../Models/Operations/GetPropertyChargeRequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |

### Response

**[?Operations\GetPropertyChargeResponse](../../Models/Operations/GetPropertyChargeResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listPropertyCharges

Returns a list of PropertyCharges. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listPropertyCharges" method="get" path="/property/{connection_id}/charge" -->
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

$request = new Operations\ListPropertyChargesRequest(
    connectionId: '<id>',
);

$response = $sdk->charge->listPropertyCharges(
    request: $request
);

if ($response->propertyCharges !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\ListPropertyChargesRequest](../../Models/Operations/ListPropertyChargesRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\ListPropertyChargesResponse](../../Models/Operations/ListPropertyChargesResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchPropertyCharge

Updates the PropertyCharge identified by `id`. Provide the unified PropertyCharge fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchPropertyCharge" method="patch" path="/property/{connection_id}/charge/{id}" example="property_charge" -->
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

$request = new Operations\PatchPropertyChargeRequest(
    propertyCharge: new Shared\PropertyCharge(
        balanceAmount: 2174,
        createdAt: Utils\Utils::parseDateTime('2020-02-13T15:06:35.052Z'),
        currency: 'USD',
        dueAt: Utils\Utils::parseDateTime('2023-06-13T08:54:02.758Z'),
        id: 'c8f5e14f-77e9-40ed-ae26-6c8e78295603',
        isRecurring: true,
        metadata: [],
        name: 'Rent',
        postedAt: Utils\Utils::parseDateTime('2023-06-13T08:54:02.758Z'),
        totalAmount: 2174,
        type: Shared\PropertyChargeType::Rent,
        updatedAt: Utils\Utils::parseDateTime('2021-08-09T08:35:53.304Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->charge->patchPropertyCharge(
    request: $request
);

if ($response->propertyCharge !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\PatchPropertyChargeRequest](../../Models/Operations/PatchPropertyChargeRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\PatchPropertyChargeResponse](../../Models/Operations/PatchPropertyChargeResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## removePropertyCharge

Deletes the PropertyCharge identified by `id`.

### Example Usage

<!-- UsageSnippet language="php" operationID="removePropertyCharge" method="delete" path="/property/{connection_id}/charge/{id}" -->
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

$request = new Operations\RemovePropertyChargeRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->charge->removePropertyCharge(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `$request`                                                                                       | [Operations\RemovePropertyChargeRequest](../../Models/Operations/RemovePropertyChargeRequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |

### Response

**[?Operations\RemovePropertyChargeResponse](../../Models/Operations/RemovePropertyChargeResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updatePropertyCharge

Updates the PropertyCharge identified by `id`. Provide the unified PropertyCharge fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="updatePropertyCharge" method="put" path="/property/{connection_id}/charge/{id}" example="property_charge" -->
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

$request = new Operations\UpdatePropertyChargeRequest(
    propertyCharge: new Shared\PropertyCharge(
        balanceAmount: 2174,
        createdAt: Utils\Utils::parseDateTime('2020-02-13T15:06:35.052Z'),
        currency: 'USD',
        dueAt: Utils\Utils::parseDateTime('2023-06-13T08:54:02.758Z'),
        id: 'c8f5e14f-77e9-40ed-ae26-6c8e78295603',
        isRecurring: true,
        metadata: [],
        name: 'Rent',
        postedAt: Utils\Utils::parseDateTime('2023-06-13T08:54:02.758Z'),
        totalAmount: 2174,
        type: Shared\PropertyChargeType::Rent,
        updatedAt: Utils\Utils::parseDateTime('2021-08-09T08:35:53.304Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->charge->updatePropertyCharge(
    request: $request
);

if ($response->propertyCharge !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `$request`                                                                                       | [Operations\UpdatePropertyChargeRequest](../../Models/Operations/UpdatePropertyChargeRequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |

### Response

**[?Operations\UpdatePropertyChargeResponse](../../Models/Operations/UpdatePropertyChargeResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |