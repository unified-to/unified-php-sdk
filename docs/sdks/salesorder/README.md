# Salesorder

## Overview

### Available Operations

* [createAccountingSalesorder](#createaccountingsalesorder) - Create a salesorder
* [getAccountingSalesorder](#getaccountingsalesorder) - Retrieve a salesorder
* [listAccountingSalesorders](#listaccountingsalesorders) - List all salesorders
* [patchAccountingSalesorder](#patchaccountingsalesorder) - Update a salesorder
* [removeAccountingSalesorder](#removeaccountingsalesorder) - Remove a salesorder
* [updateAccountingSalesorder](#updateaccountingsalesorder) - Update a salesorder

## createAccountingSalesorder

Creates a AccountingSalesorder. Provide the unified AccountingSalesorder fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AccountingSalesorder.

### Example Usage

<!-- UsageSnippet language="php" operationID="createAccountingSalesorder" method="post" path="/accounting/{connection_id}/salesorder" example="accounting_salesorder" -->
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

$request = new Operations\CreateAccountingSalesorderRequest(
    accountingSalesorder: new Shared\AccountingSalesorder(
        balanceAmount: 0,
        billingAddress: new Shared\PropertyAccountingSalesorderBillingAddress(
            address1: '1487 Valley Road',
            address2: 'Apt. 287',
            city: 'Lake Angelina',
            countryCode: 'US',
            postalCode: '85469-3199',
            region: 'Georgia',
            regionCode: 'MT',
        ),
        categoryIds: [],
        closedAt: Utils\Utils::parseDateTime('2023-04-09T04:47:42.690Z'),
        createdAt: Utils\Utils::parseDateTime('2022-01-17T16:11:50.310Z'),
        currency: 'USD',
        discountAmount: 0,
        fees: [],
        fulfillmentType: Shared\FulfillmentType::Other,
        id: 'eab6bf68-d694-4b53-8ed8-2570a3ccfcc0',
        lineitems: [],
        metadata: [],
        orderNumber: '832663',
        paidAmount: 0,
        payments: [],
        postedAt: Utils\Utils::parseDateTime('2022-01-17T16:11:50.310Z'),
        refundedAmount: 0,
        salesChannel: 'Wholesale',
        serviceChargeAmount: 0,
        shippingAddress: new Shared\PropertyAccountingSalesorderShippingAddress(
            address1: '781 Darrell Coves',
            city: 'Annabelfield',
            countryCode: 'US',
            postalCode: '92148-4116',
            region: 'Virginia',
            regionCode: 'WI',
        ),
        status: Shared\AccountingSalesorderStatus::Paid,
        subtotalAmount: 0,
        taxAmount: 0,
        tipAmount: 0,
        totalAmount: 0,
        updatedAt: Utils\Utils::parseDateTime('2023-04-09T04:47:42.690Z'),
    ),
    connectionId: '<id>',
);

$response = $sdk->salesorder->createAccountingSalesorder(
    request: $request
);

if ($response->accountingSalesorder !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                    | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `$request`                                                                                                   | [Operations\CreateAccountingSalesorderRequest](../../Models/Operations/CreateAccountingSalesorderRequest.md) | :heavy_check_mark:                                                                                           | The request object to use for the request.                                                                   |

### Response

**[?Operations\CreateAccountingSalesorderResponse](../../Models/Operations/CreateAccountingSalesorderResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getAccountingSalesorder

Retrieves a single AccountingSalesorder by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getAccountingSalesorder" method="get" path="/accounting/{connection_id}/salesorder/{id}" -->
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

$request = new Operations\GetAccountingSalesorderRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->salesorder->getAccountingSalesorder(
    request: $request
);

if ($response->accountingSalesorder !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `$request`                                                                                             | [Operations\GetAccountingSalesorderRequest](../../Models/Operations/GetAccountingSalesorderRequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |

### Response

**[?Operations\GetAccountingSalesorderResponse](../../Models/Operations/GetAccountingSalesorderResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listAccountingSalesorders

Returns a list of AccountingSalesorders. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listAccountingSalesorders" method="get" path="/accounting/{connection_id}/salesorder" -->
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

$request = new Operations\ListAccountingSalesordersRequest(
    connectionId: '<id>',
);

$response = $sdk->salesorder->listAccountingSalesorders(
    request: $request
);

if ($response->accountingSalesorders !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                                 | [Operations\ListAccountingSalesordersRequest](../../Models/Operations/ListAccountingSalesordersRequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |

### Response

**[?Operations\ListAccountingSalesordersResponse](../../Models/Operations/ListAccountingSalesordersResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchAccountingSalesorder

Updates the AccountingSalesorder identified by `id`. Provide the unified AccountingSalesorder fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchAccountingSalesorder" method="patch" path="/accounting/{connection_id}/salesorder/{id}" example="accounting_salesorder" -->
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

$request = new Operations\PatchAccountingSalesorderRequest(
    accountingSalesorder: new Shared\AccountingSalesorder(
        balanceAmount: 0,
        billingAddress: new Shared\PropertyAccountingSalesorderBillingAddress(
            address1: '1487 Valley Road',
            address2: 'Apt. 287',
            city: 'Lake Angelina',
            countryCode: 'US',
            postalCode: '85469-3199',
            region: 'Georgia',
            regionCode: 'MT',
        ),
        categoryIds: [],
        closedAt: Utils\Utils::parseDateTime('2023-04-09T04:47:42.696Z'),
        createdAt: Utils\Utils::parseDateTime('2022-01-17T16:11:50.310Z'),
        currency: 'USD',
        discountAmount: 0,
        fees: [],
        fulfillmentType: Shared\FulfillmentType::Other,
        id: '44d50acf-e69c-4b21-bccf-934047ded0b5',
        lineitems: [],
        metadata: [],
        orderNumber: '832663',
        paidAmount: 0,
        payments: [],
        postedAt: Utils\Utils::parseDateTime('2022-01-17T16:11:50.310Z'),
        refundedAmount: 0,
        salesChannel: 'Wholesale',
        serviceChargeAmount: 0,
        shippingAddress: new Shared\PropertyAccountingSalesorderShippingAddress(
            address1: '781 Darrell Coves',
            city: 'Annabelfield',
            countryCode: 'US',
            postalCode: '92148-4116',
            region: 'Virginia',
            regionCode: 'WI',
        ),
        status: Shared\AccountingSalesorderStatus::Paid,
        subtotalAmount: 0,
        taxAmount: 0,
        tipAmount: 0,
        totalAmount: 0,
        updatedAt: Utils\Utils::parseDateTime('2023-04-09T04:47:42.696Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->salesorder->patchAccountingSalesorder(
    request: $request
);

if ($response->accountingSalesorder !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                                 | [Operations\PatchAccountingSalesorderRequest](../../Models/Operations/PatchAccountingSalesorderRequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |

### Response

**[?Operations\PatchAccountingSalesorderResponse](../../Models/Operations/PatchAccountingSalesorderResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## removeAccountingSalesorder

Deletes the AccountingSalesorder identified by `id`.

### Example Usage

<!-- UsageSnippet language="php" operationID="removeAccountingSalesorder" method="delete" path="/accounting/{connection_id}/salesorder/{id}" -->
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

$request = new Operations\RemoveAccountingSalesorderRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->salesorder->removeAccountingSalesorder(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                    | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `$request`                                                                                                   | [Operations\RemoveAccountingSalesorderRequest](../../Models/Operations/RemoveAccountingSalesorderRequest.md) | :heavy_check_mark:                                                                                           | The request object to use for the request.                                                                   |

### Response

**[?Operations\RemoveAccountingSalesorderResponse](../../Models/Operations/RemoveAccountingSalesorderResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updateAccountingSalesorder

Updates the AccountingSalesorder identified by `id`. Provide the unified AccountingSalesorder fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="updateAccountingSalesorder" method="put" path="/accounting/{connection_id}/salesorder/{id}" example="accounting_salesorder" -->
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

$request = new Operations\UpdateAccountingSalesorderRequest(
    accountingSalesorder: new Shared\AccountingSalesorder(
        balanceAmount: 0,
        billingAddress: new Shared\PropertyAccountingSalesorderBillingAddress(
            address1: '1487 Valley Road',
            address2: 'Apt. 287',
            city: 'Lake Angelina',
            countryCode: 'US',
            postalCode: '85469-3199',
            region: 'Georgia',
            regionCode: 'MT',
        ),
        categoryIds: [],
        closedAt: Utils\Utils::parseDateTime('2023-04-09T04:47:42.696Z'),
        createdAt: Utils\Utils::parseDateTime('2022-01-17T16:11:50.310Z'),
        currency: 'USD',
        discountAmount: 0,
        fees: [],
        fulfillmentType: Shared\FulfillmentType::Other,
        id: '44d50acf-e69c-4b21-bccf-934047ded0b5',
        lineitems: [],
        metadata: [],
        orderNumber: '832663',
        paidAmount: 0,
        payments: [],
        postedAt: Utils\Utils::parseDateTime('2022-01-17T16:11:50.310Z'),
        refundedAmount: 0,
        salesChannel: 'Wholesale',
        serviceChargeAmount: 0,
        shippingAddress: new Shared\PropertyAccountingSalesorderShippingAddress(
            address1: '781 Darrell Coves',
            city: 'Annabelfield',
            countryCode: 'US',
            postalCode: '92148-4116',
            region: 'Virginia',
            regionCode: 'WI',
        ),
        status: Shared\AccountingSalesorderStatus::Paid,
        subtotalAmount: 0,
        taxAmount: 0,
        tipAmount: 0,
        totalAmount: 0,
        updatedAt: Utils\Utils::parseDateTime('2023-04-09T04:47:42.696Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->salesorder->updateAccountingSalesorder(
    request: $request
);

if ($response->accountingSalesorder !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                    | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `$request`                                                                                                   | [Operations\UpdateAccountingSalesorderRequest](../../Models/Operations/UpdateAccountingSalesorderRequest.md) | :heavy_check_mark:                                                                                           | The request object to use for the request.                                                                   |

### Response

**[?Operations\UpdateAccountingSalesorderResponse](../../Models/Operations/UpdateAccountingSalesorderResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |