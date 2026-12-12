# Call

## Overview

### Available Operations

* [createUcCall](#createuccall) - Create a call
* [getUcCall](#getuccall) - Retrieve a call
* [listUcCalls](#listuccalls) - List all calls
* [patchUcCall](#patchuccall) - Update a call
* [updateUcCall](#updateuccall) - Update a call

## createUcCall

Creates a UcCall. Provide the unified UcCall fields in the request body; they are mapped to the provider's API. Returns the created UcCall.

### Example Usage

<!-- UsageSnippet language="php" operationID="createUcCall" method="post" path="/uc/{connection_id}/call" example="uc_call" -->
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

$request = new Operations\CreateUcCallRequest(
    ucCall: new Shared\UcCall(
        answerAt: Utils\Utils::parseDateTime('2025-06-13T05:29:10.312Z'),
        contacts: [],
        conversationIdentifier: '8e9149c4-322e-4ddb-8912-888ab64c6f27',
        costAmount: 2.7016,
        createdAt: Utils\Utils::parseDateTime('2023-04-22T19:05:34.882Z'),
        currency: 'USD',
        disposition: 'CALLBACK',
        durationSeconds: 2132,
        endAt: Utils\Utils::parseDateTime('2024-06-15T11:21:26.464Z'),
        id: '8e9149c4-322e-4ddb-8912-888ab64c6f27',
        isPrivate: false,
        metadata: [
            new Shared\UcMetadata(
                extraData: [

                ],
                format: Shared\UcMetadataFormat::Text,
                id: '6a5d8775-2f83-476d-87ec-88e02f515f61',
                namespace: 'custom',
                slug: 'custom_field',
                value: 'curo',
            ),
        ],
        notes: 'Torrens est arbor audentia laboriosam.',
        queueIdentifier: 'YvIYeD8s',
        startAt: Utils\Utils::parseDateTime('2023-12-27T03:01:44.805Z'),
        status: Shared\UcCallStatus::InProgress,
        tags: [
            'ratione',
        ],
        telephone: new Shared\PropertyUcCallTelephone(
            telephone: '(507) 787-3877',
            type: Shared\PropertyUcCallTelephoneType::Mobile,
        ),
        type: Shared\UcCallType::Inbound,
        updatedAt: Utils\Utils::parseDateTime('2023-08-07T12:43:27.794Z'),
        userPhone: '1-894-431-7163 x39343',
    ),
    connectionId: '<id>',
);

$response = $sdk->call->createUcCall(
    request: $request
);

if ($response->ucCall !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                        | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `$request`                                                                       | [Operations\CreateUcCallRequest](../../Models/Operations/CreateUcCallRequest.md) | :heavy_check_mark:                                                               | The request object to use for the request.                                       |

### Response

**[?Operations\CreateUcCallResponse](../../Models/Operations/CreateUcCallResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getUcCall

Retrieves a single UcCall by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getUcCall" method="get" path="/uc/{connection_id}/call/{id}" -->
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

$request = new Operations\GetUcCallRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->call->getUcCall(
    request: $request
);

if ($response->ucCall !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                  | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `$request`                                                                 | [Operations\GetUcCallRequest](../../Models/Operations/GetUcCallRequest.md) | :heavy_check_mark:                                                         | The request object to use for the request.                                 |

### Response

**[?Operations\GetUcCallResponse](../../Models/Operations/GetUcCallResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listUcCalls

Returns a list of UcCalls. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listUcCalls" method="get" path="/uc/{connection_id}/call" -->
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

$request = new Operations\ListUcCallsRequest(
    connectionId: '<id>',
);

$response = $sdk->call->listUcCalls(
    request: $request
);

if ($response->ucCalls !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                      | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `$request`                                                                     | [Operations\ListUcCallsRequest](../../Models/Operations/ListUcCallsRequest.md) | :heavy_check_mark:                                                             | The request object to use for the request.                                     |

### Response

**[?Operations\ListUcCallsResponse](../../Models/Operations/ListUcCallsResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchUcCall

Updates the UcCall identified by `id`. Provide the unified UcCall fields to change in the request body.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchUcCall" method="patch" path="/uc/{connection_id}/call/{id}" example="uc_call" -->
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

$request = new Operations\PatchUcCallRequest(
    ucCall: new Shared\UcCall(
        answerAt: Utils\Utils::parseDateTime('2025-06-13T05:29:10.319Z'),
        contacts: [],
        conversationIdentifier: '8c6af78a-6b20-4835-9071-0487779f8ae0',
        costAmount: 2.7016,
        createdAt: Utils\Utils::parseDateTime('2023-04-22T19:05:34.882Z'),
        currency: 'USD',
        disposition: 'CALLBACK',
        durationSeconds: 2132,
        endAt: Utils\Utils::parseDateTime('2024-06-15T11:21:26.468Z'),
        id: '8c6af78a-6b20-4835-9071-0487779f8ae0',
        isPrivate: false,
        metadata: [
            new Shared\UcMetadata(
                extraData: [

                ],
                format: Shared\UcMetadataFormat::Text,
                id: 'd8a96de0-05bd-4e0d-a56c-ee4032226d7e',
                namespace: 'custom',
                slug: 'custom_field',
                value: 'curo',
            ),
        ],
        notes: 'Torrens est arbor audentia laboriosam.',
        queueIdentifier: 'YvIYeD8s',
        startAt: Utils\Utils::parseDateTime('2023-12-27T03:01:44.807Z'),
        status: Shared\UcCallStatus::InProgress,
        tags: [
            'ratione',
        ],
        telephone: new Shared\PropertyUcCallTelephone(
            telephone: '(507) 787-3877',
            type: Shared\PropertyUcCallTelephoneType::Mobile,
        ),
        type: Shared\UcCallType::Inbound,
        updatedAt: Utils\Utils::parseDateTime('2023-08-07T12:43:27.795Z'),
        userPhone: '1-894-431-7163 x39343',
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->call->patchUcCall(
    request: $request
);

if ($response->ucCall !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                      | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `$request`                                                                     | [Operations\PatchUcCallRequest](../../Models/Operations/PatchUcCallRequest.md) | :heavy_check_mark:                                                             | The request object to use for the request.                                     |

### Response

**[?Operations\PatchUcCallResponse](../../Models/Operations/PatchUcCallResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updateUcCall

Updates the UcCall identified by `id`. Provide the unified UcCall fields to change in the request body.

### Example Usage

<!-- UsageSnippet language="php" operationID="updateUcCall" method="put" path="/uc/{connection_id}/call/{id}" example="uc_call" -->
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

$request = new Operations\UpdateUcCallRequest(
    ucCall: new Shared\UcCall(
        answerAt: Utils\Utils::parseDateTime('2025-06-13T05:29:10.319Z'),
        contacts: [],
        conversationIdentifier: '8c6af78a-6b20-4835-9071-0487779f8ae0',
        costAmount: 2.7016,
        createdAt: Utils\Utils::parseDateTime('2023-04-22T19:05:34.882Z'),
        currency: 'USD',
        disposition: 'CALLBACK',
        durationSeconds: 2132,
        endAt: Utils\Utils::parseDateTime('2024-06-15T11:21:26.468Z'),
        id: '8c6af78a-6b20-4835-9071-0487779f8ae0',
        isPrivate: false,
        metadata: [
            new Shared\UcMetadata(
                extraData: [

                ],
                format: Shared\UcMetadataFormat::Text,
                id: 'd8a96de0-05bd-4e0d-a56c-ee4032226d7e',
                namespace: 'custom',
                slug: 'custom_field',
                value: 'curo',
            ),
        ],
        notes: 'Torrens est arbor audentia laboriosam.',
        queueIdentifier: 'YvIYeD8s',
        startAt: Utils\Utils::parseDateTime('2023-12-27T03:01:44.807Z'),
        status: Shared\UcCallStatus::InProgress,
        tags: [
            'ratione',
        ],
        telephone: new Shared\PropertyUcCallTelephone(
            telephone: '(507) 787-3877',
            type: Shared\PropertyUcCallTelephoneType::Mobile,
        ),
        type: Shared\UcCallType::Inbound,
        updatedAt: Utils\Utils::parseDateTime('2023-08-07T12:43:27.795Z'),
        userPhone: '1-894-431-7163 x39343',
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->call->updateUcCall(
    request: $request
);

if ($response->ucCall !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                        | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `$request`                                                                       | [Operations\UpdateUcCallRequest](../../Models/Operations/UpdateUcCallRequest.md) | :heavy_check_mark:                                                               | The request object to use for the request.                                       |

### Response

**[?Operations\UpdateUcCallResponse](../../Models/Operations/UpdateUcCallResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |