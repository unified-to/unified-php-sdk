# Quote

## Overview

### Available Operations

* [createAccountingQuote](#createaccountingquote) - Create a quote
* [createPrintingQuote](#createprintingquote) - Create a quote
* [createPropertyQuote](#createpropertyquote) - Create a quote
* [getAccountingQuote](#getaccountingquote) - Retrieve a quote
* [listAccountingQuotes](#listaccountingquotes) - List all quotes
* [patchAccountingQuote](#patchaccountingquote) - Update a quote
* [removeAccountingQuote](#removeaccountingquote) - Remove a quote
* [updateAccountingQuote](#updateaccountingquote) - Update a quote

## createAccountingQuote

Creates a AccountingQuote. Provide the unified AccountingQuote fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AccountingQuote.

### Example Usage

<!-- UsageSnippet language="php" operationID="createAccountingQuote" method="post" path="/accounting/{connection_id}/quote" -->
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

$request = new Operations\CreateAccountingQuoteRequest(
    accountingQuote: new Shared\AccountingQuote(),
    connectionId: '<id>',
);

$response = $sdk->quote->createAccountingQuote(
    request: $request
);

if ($response->accountingQuote !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `$request`                                                                                         | [Operations\CreateAccountingQuoteRequest](../../Models/Operations/CreateAccountingQuoteRequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |

### Response

**[?Operations\CreateAccountingQuoteResponse](../../Models/Operations/CreateAccountingQuoteResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## createPrintingQuote

Creates a PrintingQuote. Provide the unified PrintingQuote fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PrintingQuote.

### Example Usage

<!-- UsageSnippet language="php" operationID="createPrintingQuote" method="post" path="/printing/{connection_id}/quote" example="printing_quote" -->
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

$request = new Operations\CreatePrintingQuoteRequest(
    printingQuote: new Shared\PrintingQuote(
        createdAt: Utils\Utils::parseDateTime('2019-01-02T03:42:06.944Z'),
        currency: 'USD',
        discountAmount: 0,
        id: '029f46c3-5e56-4a86-97dd-863cb3f08eac',
        lineitems: [
            new Shared\PrintingLineitem(
                files: [
                    new Shared\PrintingLineitemFile(
                        placement: 'default',
                        url: 'https://picsum.photos/seed/0Y5Bjnoiwx/3057/3113',
                    ),
                ],
                id: '1',
                name: 'Practical Wooden Salad',
                quantity: 2,
                retailPriceAmount: 50.83,
                unitPriceAmount: 21.72,
            ),
            new Shared\PrintingLineitem(
                files: [
                    new Shared\PrintingLineitemFile(
                        placement: 'default',
                        url: 'https://picsum.photos/seed/rcPUF/2295/1801',
                    ),
                ],
                id: '2',
                name: 'Handmade Gold Car',
                quantity: 4,
                retailPriceAmount: 35.47,
                sku: 'I79GIBCK',
                unitPriceAmount: 17.64,
            ),
        ],
        metadata: [],
        shippingAddress: new Shared\PropertyPrintingQuoteShippingAddress(
            address1: '4290 Garden Street',
            address2: 'Suite 874',
            city: 'Cartwrightshire',
            companyName: 'Kris and Sons',
            country: 'United States',
            countryCode: 'US',
            email: 'jada73@hotmail.com',
            name: 'Heaven Crist',
            postalCode: '92871',
            region: 'North Carolina',
            regionCode: 'KY',
            telephone: '653.412.8900 x9387',
        ),
        shippingAmount: 4.69,
        shippingMethod: 'STANDARD',
        shippingOptions: [
            new Shared\PrintingShippingoption(
                amount: 4.69,
                code: 'STANDARD',
                currency: 'USD',
                maxDeliveryDays: 5,
                minDeliveryDays: 3,
                name: 'Flat Rate (3-5 business days after fulfillment)',
            ),
            new Shared\PrintingShippingoption(
                amount: 12.99,
                code: 'EXPRESS',
                currency: 'USD',
                maxDeliveryDays: 3,
                minDeliveryDays: 1,
                name: 'Express (1-3 business days after fulfillment)',
            ),
        ],
        subtotalAmount: 114,
        taxAmount: 9.12,
        totalAmount: 127.81,
        updatedAt: Utils\Utils::parseDateTime('2019-01-02T03:42:06.944Z'),
    ),
    connectionId: '<id>',
);

$response = $sdk->quote->createPrintingQuote(
    request: $request
);

if ($response->printingQuote !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\CreatePrintingQuoteRequest](../../Models/Operations/CreatePrintingQuoteRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\CreatePrintingQuoteResponse](../../Models/Operations/CreatePrintingQuoteResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## createPropertyQuote

Creates a PropertyQuote. Provide the unified PropertyQuote fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyQuote.

### Example Usage

<!-- UsageSnippet language="php" operationID="createPropertyQuote" method="post" path="/property/{connection_id}/quote" example="property_quote" -->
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

$request = new Operations\CreatePropertyQuoteRequest(
    propertyQuote: new Shared\PropertyQuote(
        adults: 1,
        children: 1,
        createdAt: Utils\Utils::parseDateTime('2020-12-18T19:14:11.415Z'),
        currency: 'USD',
        depositAmount: 594.54,
        endAt: Utils\Utils::parseDateTime('2027-01-03'),
        guests: 2,
        id: 'ac4e0d66-2a25-414b-ae1d-2b32aca58398',
        lineItems: [
            new Shared\PropertyLineitem(
                amount: 1665,
                description: '9 nights',
                isMandatory: true,
                name: 'Accommodation',
                type: Shared\PropertyLineitemType::Base,
            ),
            new Shared\PropertyLineitem(
                amount: 117,
                isMandatory: true,
                name: 'Cleaning fee',
                type: Shared\PropertyLineitemType::Fee,
            ),
            new Shared\PropertyLineitem(
                amount: 199.8,
                isMandatory: true,
                name: 'Lodging tax',
                type: Shared\PropertyLineitemType::Tax,
            ),
        ],
        startAt: Utils\Utils::parseDateTime('2026-12-25'),
        totalAmount: 1981.8,
    ),
    connectionId: '<id>',
);

$response = $sdk->quote->createPropertyQuote(
    request: $request
);

if ($response->propertyQuote !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\CreatePropertyQuoteRequest](../../Models/Operations/CreatePropertyQuoteRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\CreatePropertyQuoteResponse](../../Models/Operations/CreatePropertyQuoteResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getAccountingQuote

Retrieves a single AccountingQuote by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getAccountingQuote" method="get" path="/accounting/{connection_id}/quote/{id}" -->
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

$request = new Operations\GetAccountingQuoteRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->quote->getAccountingQuote(
    request: $request
);

if ($response->accountingQuote !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `$request`                                                                                   | [Operations\GetAccountingQuoteRequest](../../Models/Operations/GetAccountingQuoteRequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |

### Response

**[?Operations\GetAccountingQuoteResponse](../../Models/Operations/GetAccountingQuoteResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listAccountingQuotes

Returns a list of AccountingQuotes. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listAccountingQuotes" method="get" path="/accounting/{connection_id}/quote" -->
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

$request = new Operations\ListAccountingQuotesRequest(
    connectionId: '<id>',
);

$response = $sdk->quote->listAccountingQuotes(
    request: $request
);

if ($response->accountingQuotes !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `$request`                                                                                       | [Operations\ListAccountingQuotesRequest](../../Models/Operations/ListAccountingQuotesRequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |

### Response

**[?Operations\ListAccountingQuotesResponse](../../Models/Operations/ListAccountingQuotesResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchAccountingQuote

Updates the AccountingQuote identified by `id`. Provide the unified AccountingQuote fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchAccountingQuote" method="patch" path="/accounting/{connection_id}/quote/{id}" -->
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

$request = new Operations\PatchAccountingQuoteRequest(
    accountingQuote: new Shared\AccountingQuote(),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->quote->patchAccountingQuote(
    request: $request
);

if ($response->accountingQuote !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `$request`                                                                                       | [Operations\PatchAccountingQuoteRequest](../../Models/Operations/PatchAccountingQuoteRequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |

### Response

**[?Operations\PatchAccountingQuoteResponse](../../Models/Operations/PatchAccountingQuoteResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## removeAccountingQuote

Deletes the AccountingQuote identified by `id`.

### Example Usage

<!-- UsageSnippet language="php" operationID="removeAccountingQuote" method="delete" path="/accounting/{connection_id}/quote/{id}" -->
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

$request = new Operations\RemoveAccountingQuoteRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->quote->removeAccountingQuote(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `$request`                                                                                         | [Operations\RemoveAccountingQuoteRequest](../../Models/Operations/RemoveAccountingQuoteRequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |

### Response

**[?Operations\RemoveAccountingQuoteResponse](../../Models/Operations/RemoveAccountingQuoteResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updateAccountingQuote

Updates the AccountingQuote identified by `id`. Provide the unified AccountingQuote fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="updateAccountingQuote" method="put" path="/accounting/{connection_id}/quote/{id}" -->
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

$request = new Operations\UpdateAccountingQuoteRequest(
    accountingQuote: new Shared\AccountingQuote(),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->quote->updateAccountingQuote(
    request: $request
);

if ($response->accountingQuote !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `$request`                                                                                         | [Operations\UpdateAccountingQuoteRequest](../../Models/Operations/UpdateAccountingQuoteRequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |

### Response

**[?Operations\UpdateAccountingQuoteResponse](../../Models/Operations/UpdateAccountingQuoteResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |