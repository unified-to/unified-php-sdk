# Audiencemember

## Overview

### Available Operations

* [createAdsAudiencemember](#createadsaudiencemember) - Create an audiencemember

## createAdsAudiencemember

Creates a AdsAudiencemember. Provide the unified AdsAudiencemember fields in the request body; they are mapped to the provider's API. Returns the created AdsAudiencemember.

### Example Usage

<!-- UsageSnippet language="php" operationID="createAdsAudiencemember" method="post" path="/ads/{connection_id}/audiencemember" example="ads_audiencemember" -->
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

$request = new Operations\CreateAdsAudiencememberRequest(
    adsAudiencemember: new Shared\AdsAudiencemember(
        action: Shared\Action::Add,
        adPersonalizationConsent: Shared\AdPersonalizationConsent::Granted,
        adUserDataConsent: Shared\AdUserDataConsent::Granted,
        companyName: 'Crist, Moen and Shanahan',
        country: 'US',
        createdAt: Utils\Utils::parseDateTime('2021-05-06T13:32:24.653Z'),
        emails: [
            'Dolly.Johnson30@gmail.com',
        ],
        firstName: 'Amber',
        id: 'c3707ad2-093d-42c4-8128-74269d38841e',
        jobTitle: 'Chief Assurance Administrator',
        lastName: 'O\'Reilly',
        metadata: [],
        postalCode: '92677',
        updatedAt: Utils\Utils::parseDateTime('2025-09-06T05:24:24.416Z'),
    ),
    connectionId: '<id>',
);

$response = $sdk->audiencemember->createAdsAudiencemember(
    request: $request
);

if ($response->adsAudiencemember !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `$request`                                                                                             | [Operations\CreateAdsAudiencememberRequest](../../Models/Operations/CreateAdsAudiencememberRequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |

### Response

**[?Operations\CreateAdsAudiencememberResponse](../../Models/Operations/CreateAdsAudiencememberResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |