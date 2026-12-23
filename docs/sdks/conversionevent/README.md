# Conversionevent

## Overview

### Available Operations

* [createAdsConversionevent](#createadsconversionevent) - Create a conversionevent

## createAdsConversionevent

Creates a AdsConversionevent. Provide the unified AdsConversionevent fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsConversionevent.

### Example Usage

<!-- UsageSnippet language="php" operationID="createAdsConversionevent" method="post" path="/ads/{connection_id}/conversionevent" example="ads_conversionevent" -->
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

$request = new Operations\CreateAdsConversioneventRequest(
    adsConversionevent: new Shared\AdsConversionevent(
        adUserDataConsent: Shared\AdsConversioneventAdUserDataConsent::Granted,
        category: Shared\AdsConversioneventCategory::Purchase,
        clickIdentifier: 'zP0SnlEAm31SxzqDwKN64seOZNbVauqmHxJ92aed',
        clickIdentifierType: Shared\ClickIdentifierType::Gclid,
        createdAt: Utils\Utils::parseDateTime('2022-10-25T23:05:38.574Z'),
        currency: 'USD',
        emails: [
            'Giuseppe71@gmail.com',
        ],
        eventIdentifier: '43af85e4-db0e-4351-968f-8df92f480f7e',
        id: '333bedbf-ad75-475a-a4a3-7c91ba10a404',
        items: [
            new Shared\AdsConversioneventItem(
                identifier: 'uVc1e9Ay',
                priceAmount: 59.20555452397093,
                quantity: 1,
            ),
        ],
        metadata: [],
        occurredAt: Utils\Utils::parseDateTime('2022-10-25T23:05:38.574Z'),
        orderIdentifier: 'mkjGTPiZL0HX',
        source: Shared\Source::Website,
        sourceUrl: 'https://circular-mixture.name/',
        type: Shared\AdsConversioneventType::Conversion,
        updatedAt: Utils\Utils::parseDateTime('2024-10-18T12:17:59.866Z'),
        userAgent: 'Mozilla/5.0 (compatible; MSIE 8.0; Windows NT 5.1; Trident/4.0)',
        valueAmount: 23.588218060322106,
    ),
    connectionId: '<id>',
);

$response = $sdk->conversionevent->createAdsConversionevent(
    request: $request
);

if ($response->adsConversionevent !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                               | [Operations\CreateAdsConversioneventRequest](../../Models/Operations/CreateAdsConversioneventRequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |

### Response

**[?Operations\CreateAdsConversioneventResponse](../../Models/Operations/CreateAdsConversioneventResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |