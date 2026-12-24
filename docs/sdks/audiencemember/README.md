# Audiencemember

## Overview

### Available Operations

* [createAdsAudiencemember](#createadsaudiencemember) - Create an audiencemember

## createAdsAudiencemember

Creates a AdsAudiencemember. Provide the unified AdsAudiencemember fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsAudiencemember.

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
        createdAt: Utils\Utils::parseDateTime('2021-05-06T13:32:24.653Z'),
        id: '0f4b777f-bd33-4836-b6f6-39b44a717017',
        isHashed: false,
        memberCount: 4,
        members: [
            new Shared\AdsAudiencememberPerson(
                adPersonalizationConsent: Shared\AdsAudiencememberPersonAdPersonalizationConsent::Granted,
                adUserDataConsent: Shared\AdsAudiencememberPersonAdUserDataConsent::Granted,
                companyName: 'Crist, Moen and Shanahan',
                country: 'US',
                emails: [
                    'Dolly.Johnson30@gmail.com',
                ],
                firstName: 'Amber',
                jobTitle: 'Chief Assurance Administrator',
                lastName: 'O\'Reilly',
                postalCode: '92677',
            ),
            new Shared\AdsAudiencememberPerson(
                adPersonalizationConsent: Shared\AdsAudiencememberPersonAdPersonalizationConsent::Granted,
                adUserDataConsent: Shared\AdsAudiencememberPersonAdUserDataConsent::Granted,
                country: 'US',
                emails: [
                    'Isabell.Rowe@gmail.com',
                ],
                firstName: 'Antoinette',
                jobTitle: 'Senior Mobility Officer',
                lastName: 'Grady',
                postalCode: '59733',
            ),
            new Shared\AdsAudiencememberPerson(
                adPersonalizationConsent: Shared\AdsAudiencememberPersonAdPersonalizationConsent::Granted,
                adUserDataConsent: Shared\AdsAudiencememberPersonAdUserDataConsent::Granted,
                companyName: 'Considine, Hyatt and D\'Amore',
                country: 'US',
                emails: [
                    'Fannie_Veum@hotmail.com',
                ],
                firstName: 'Nayeli',
                lastName: 'Hoeger',
                postalCode: '86782',
            ),
            new Shared\AdsAudiencememberPerson(
                adPersonalizationConsent: Shared\AdsAudiencememberPersonAdPersonalizationConsent::Granted,
                adUserDataConsent: Shared\AdsAudiencememberPersonAdUserDataConsent::Granted,
                country: 'US',
                emails: [
                    'Zelma_Wunsch@gmail.com',
                ],
                firstName: 'Gloria',
                lastName: 'Bins',
                postalCode: '23737',
            ),
        ],
        metadata: [],
        updatedAt: Utils\Utils::parseDateTime('2025-07-09T23:45:27.761Z'),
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