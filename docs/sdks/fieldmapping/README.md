# Fieldmapping

## Overview

### Available Operations

* [createUnifiedFieldmapping](#createunifiedfieldmapping) - Create field mappings for an integration and object
* [getUnifiedFieldmapping](#getunifiedfieldmapping) - Retrieve field mappings
* [listUnifiedFieldmappings](#listunifiedfieldmappings) - List field mappings
* [patchUnifiedFieldmapping](#patchunifiedfieldmapping) - Update field mappings
* [removeUnifiedFieldmapping](#removeunifiedfieldmapping) - Remove field mappings
* [updateUnifiedFieldmapping](#updateunifiedfieldmapping) - Update field mappings

## createUnifiedFieldmapping

Create field mappings for an integration and object

### Example Usage

<!-- UsageSnippet language="php" operationID="createUnifiedFieldmapping" method="post" path="/unified/fieldmapping" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Unified\Unified_to;
use Unified\Unified_to\Models\Shared;

$sdk = Unified_to\UnifiedTo::builder()
    ->setSecurity(
        '<YOUR_API_KEY_HERE>'
    )
    ->build();

$request = new Shared\Fieldmapping(
    integrationType: '<value>',
    mappings: [
        new Shared\FieldmappingMapping(
            name: '<value>',
            source: '<value>',
        ),
    ],
    objectType: Shared\FieldmappingObjectType::HrisEmployee,
);

$response = $sdk->fieldmapping->createUnifiedFieldmapping(
    request: $request
);

if ($response->fieldmapping !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                  | Type                                                       | Required                                                   | Description                                                |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| `$request`                                                 | [Shared\Fieldmapping](../../Models/Shared/Fieldmapping.md) | :heavy_check_mark:                                         | The request object to use for the request.                 |

### Response

**[?Operations\CreateUnifiedFieldmappingResponse](../../Models/Operations/CreateUnifiedFieldmappingResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getUnifiedFieldmapping

Retrieve field mappings

### Example Usage

<!-- UsageSnippet language="php" operationID="getUnifiedFieldmapping" method="get" path="/unified/fieldmapping/{id}" -->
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

$request = new Operations\GetUnifiedFieldmappingRequest(
    id: '<id>',
);

$response = $sdk->fieldmapping->getUnifiedFieldmapping(
    request: $request
);

if ($response->fieldmapping !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\GetUnifiedFieldmappingRequest](../../Models/Operations/GetUnifiedFieldmappingRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\GetUnifiedFieldmappingResponse](../../Models/Operations/GetUnifiedFieldmappingResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listUnifiedFieldmappings

List field mappings

### Example Usage

<!-- UsageSnippet language="php" operationID="listUnifiedFieldmappings" method="get" path="/unified/fieldmapping" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Unified\Unified_to;

$sdk = Unified_to\UnifiedTo::builder()
    ->setSecurity(
        '<YOUR_API_KEY_HERE>'
    )
    ->build();



$response = $sdk->fieldmapping->listUnifiedFieldmappings(
    request: $request
);

if ($response->fieldmappings !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                               | [Operations\ListUnifiedFieldmappingsRequest](../../Models/Operations/ListUnifiedFieldmappingsRequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |

### Response

**[?Operations\ListUnifiedFieldmappingsResponse](../../Models/Operations/ListUnifiedFieldmappingsResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchUnifiedFieldmapping

Update field mappings

### Example Usage

<!-- UsageSnippet language="php" operationID="patchUnifiedFieldmapping" method="patch" path="/unified/fieldmapping/{id}" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Unified\Unified_to;
use Unified\Unified_to\Models\Operations;
use Unified\Unified_to\Models\Shared;

$sdk = Unified_to\UnifiedTo::builder()
    ->setSecurity(
        '<YOUR_API_KEY_HERE>'
    )
    ->build();

$request = new Operations\PatchUnifiedFieldmappingRequest(
    fieldmapping: new Shared\Fieldmapping(
        integrationType: '<value>',
        mappings: [],
        objectType: Shared\FieldmappingObjectType::FormsForm,
    ),
    id: '<id>',
);

$response = $sdk->fieldmapping->patchUnifiedFieldmapping(
    request: $request
);

if ($response->fieldmapping !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                               | [Operations\PatchUnifiedFieldmappingRequest](../../Models/Operations/PatchUnifiedFieldmappingRequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |

### Response

**[?Operations\PatchUnifiedFieldmappingResponse](../../Models/Operations/PatchUnifiedFieldmappingResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## removeUnifiedFieldmapping

Remove field mappings

### Example Usage

<!-- UsageSnippet language="php" operationID="removeUnifiedFieldmapping" method="delete" path="/unified/fieldmapping/{id}" -->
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

$request = new Operations\RemoveUnifiedFieldmappingRequest(
    id: '<id>',
);

$response = $sdk->fieldmapping->removeUnifiedFieldmapping(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                                 | [Operations\RemoveUnifiedFieldmappingRequest](../../Models/Operations/RemoveUnifiedFieldmappingRequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |

### Response

**[?Operations\RemoveUnifiedFieldmappingResponse](../../Models/Operations/RemoveUnifiedFieldmappingResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updateUnifiedFieldmapping

Update field mappings

### Example Usage

<!-- UsageSnippet language="php" operationID="updateUnifiedFieldmapping" method="put" path="/unified/fieldmapping/{id}" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Unified\Unified_to;
use Unified\Unified_to\Models\Operations;
use Unified\Unified_to\Models\Shared;

$sdk = Unified_to\UnifiedTo::builder()
    ->setSecurity(
        '<YOUR_API_KEY_HERE>'
    )
    ->build();

$request = new Operations\UpdateUnifiedFieldmappingRequest(
    fieldmapping: new Shared\Fieldmapping(
        integrationType: '<value>',
        mappings: [],
        objectType: Shared\FieldmappingObjectType::GenaiEmbedding,
    ),
    id: '<id>',
);

$response = $sdk->fieldmapping->updateUnifiedFieldmapping(
    request: $request
);

if ($response->fieldmapping !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                                 | [Operations\UpdateUnifiedFieldmappingRequest](../../Models/Operations/UpdateUnifiedFieldmappingRequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |

### Response

**[?Operations\UpdateUnifiedFieldmappingResponse](../../Models/Operations/UpdateUnifiedFieldmappingResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |