# Candidate

## Overview

### Available Operations

* [createAtsCandidate](#createatscandidate) - Create a candidate
* [getAtsCandidate](#getatscandidate) - Retrieve a candidate
* [listAtsCandidates](#listatscandidates) - List all candidates
* [patchAtsCandidate](#patchatscandidate) - Update a candidate
* [removeAtsCandidate](#removeatscandidate) - Remove a candidate
* [updateAtsCandidate](#updateatscandidate) - Update a candidate

## createAtsCandidate

Creates a AtsCandidate. Provide the unified AtsCandidate fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AtsCandidate.

### Example Usage

<!-- UsageSnippet language="php" operationID="createAtsCandidate" method="post" path="/ats/{connection_id}/candidate" example="ats_candidate" -->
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

$request = new Operations\CreateAtsCandidateRequest(
    atsCandidate: new Shared\AtsCandidate(
        address: new Shared\PropertyAtsCandidateAddress(
            address1: '699 Legros Falls',
            city: 'New Albertoboro',
            countryCode: 'US',
            postalCode: '85550-0688',
            region: 'Minnesota',
            regionCode: 'WY',
        ),
        companyName: 'Doyle-Kutch LLC',
        createdAt: Utils\Utils::parseDateTime('2023-10-16T05:42:56.049Z'),
        dateOfBirth: Utils\Utils::parseDateTime('1994-07-05T19:48:57.631Z'),
        education: [
            new Shared\AtsCandidateEducation(
                degree: 'decide wise',
                endAt: Utils\Utils::parseDateTime('1978-04-14T07:58:36.326Z'),
                fieldOfStudy: 'cui',
                institution: 'Kutch, Flatley and Schumm',
                level: 'phd',
                startAt: Utils\Utils::parseDateTime('1994-06-09T13:31:39.059Z'),
            ),
            new Shared\AtsCandidateEducation(
                degree: 'ironclad where',
                endAt: Utils\Utils::parseDateTime('1989-09-06T03:32:39.901Z'),
                fieldOfStudy: 'admiratio',
                institution: 'Hand Inc',
                level: 'highschool',
                startAt: Utils\Utils::parseDateTime('1992-11-28T20:23:20.311Z'),
            ),
        ],
        emails: [
            new Shared\AtsEmail(
                email: 'alyce.rempel@outlook.com',
                name: 'Alyce Rempel',
                type: Shared\AtsEmailType::Home,
            ),
        ],
        experiences: [
            new Shared\AtsCandidateExperience(
                companyName: 'Mayert - Rohan',
                description: 'Demonstro surgo sperno ustulo usitas curtus tactus consequuntur carpo.',
                endAt: Utils\Utils::parseDateTime('1974-03-01T17:02:58.824Z'),
                isCurrent: false,
                startAt: Utils\Utils::parseDateTime('1999-09-21T22:12:51.663Z'),
                title: 'Central Response Designer',
            ),
            new Shared\AtsCandidateExperience(
                companyName: 'Buckridge and Sons',
                description: 'Conscendo ipsa ara avaritia amplus.',
                endAt: Utils\Utils::parseDateTime('2004-10-14T14:01:00.717Z'),
                isCurrent: true,
                startAt: Utils\Utils::parseDateTime('1996-12-15T04:12:04.582Z'),
                title: 'Principal Brand Strategist',
            ),
        ],
        firstName: 'Alyce',
        hasDoNotContact: true,
        id: 'fd04c1f7-40bd-4b92-a59f-22324117286f',
        imageUrl: 'https://avatars.githubusercontent.com/u/99913246',
        isPrivate: false,
        jobIds: [],
        lastName: 'Rempel',
        linkUrls: [
            'https://www.linkedin.com/in/alyce-rempel',
        ],
        metadata: [
            new Shared\AtsMetadata(
                extraData: [

                ],
                format: Shared\AtsMetadataFormat::Text,
                id: '2f0949b6-36e9-4878-844d-97c3ee3add4a',
                namespace: 'custom',
                slug: 'custom_field',
                value: 'sperno',
            ),
        ],
        name: 'Alyce Rempel',
        origin: Shared\Origin::Agency,
        skills: [
            'vobis',
            'acquiro',
        ],
        sources: [
            'tripudio',
            'volup',
        ],
        summary: 'Laboriosam comitatus teres doloribus canonicus considero tersus adsuesco toties clam. Vulgo vesco venio absorbeo attonbitus complectus amor admitto occaecati. Curo deorsum conspergo ultio considero.',
        tags: [
            'alo',
        ],
        telephones: [
            new Shared\AtsTelephone(
                telephone: '(251) 489-6457',
                type: Shared\AtsTelephoneType::Mobile,
            ),
        ],
        title: 'Internal Paradigm Consultant',
        updatedAt: Utils\Utils::parseDateTime('2024-05-09T05:10:38.615Z'),
        webUrl: 'https://light-meander.com/',
    ),
    connectionId: '<id>',
);

$response = $sdk->candidate->createAtsCandidate(
    request: $request
);

if ($response->atsCandidate !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `$request`                                                                                   | [Operations\CreateAtsCandidateRequest](../../Models/Operations/CreateAtsCandidateRequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |

### Response

**[?Operations\CreateAtsCandidateResponse](../../Models/Operations/CreateAtsCandidateResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getAtsCandidate

Retrieves a single AtsCandidate by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getAtsCandidate" method="get" path="/ats/{connection_id}/candidate/{id}" -->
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

$request = new Operations\GetAtsCandidateRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->candidate->getAtsCandidate(
    request: $request
);

if ($response->atsCandidate !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `$request`                                                                             | [Operations\GetAtsCandidateRequest](../../Models/Operations/GetAtsCandidateRequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |

### Response

**[?Operations\GetAtsCandidateResponse](../../Models/Operations/GetAtsCandidateResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listAtsCandidates

Returns a list of AtsCandidates. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listAtsCandidates" method="get" path="/ats/{connection_id}/candidate" -->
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

$request = new Operations\ListAtsCandidatesRequest(
    connectionId: '<id>',
);

$response = $sdk->candidate->listAtsCandidates(
    request: $request
);

if ($response->atsCandidates !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `$request`                                                                                 | [Operations\ListAtsCandidatesRequest](../../Models/Operations/ListAtsCandidatesRequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |

### Response

**[?Operations\ListAtsCandidatesResponse](../../Models/Operations/ListAtsCandidatesResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchAtsCandidate

Updates the AtsCandidate identified by `id`. Provide the unified AtsCandidate fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchAtsCandidate" method="patch" path="/ats/{connection_id}/candidate/{id}" example="ats_candidate" -->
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

$request = new Operations\PatchAtsCandidateRequest(
    atsCandidate: new Shared\AtsCandidate(
        address: new Shared\PropertyAtsCandidateAddress(
            address1: '699 Legros Falls',
            city: 'New Albertoboro',
            countryCode: 'US',
            postalCode: '85550-0688',
            region: 'Minnesota',
            regionCode: 'WY',
        ),
        companyName: 'Doyle-Kutch LLC',
        createdAt: Utils\Utils::parseDateTime('2023-10-16T05:42:56.049Z'),
        dateOfBirth: Utils\Utils::parseDateTime('1994-07-05T19:48:57.631Z'),
        education: [
            new Shared\AtsCandidateEducation(
                degree: 'decide wise',
                endAt: Utils\Utils::parseDateTime('1978-04-14T07:58:36.326Z'),
                fieldOfStudy: 'cui',
                institution: 'Kutch, Flatley and Schumm',
                level: 'phd',
                startAt: Utils\Utils::parseDateTime('1994-06-09T13:31:39.059Z'),
            ),
            new Shared\AtsCandidateEducation(
                degree: 'ironclad where',
                endAt: Utils\Utils::parseDateTime('1989-09-06T03:32:39.901Z'),
                fieldOfStudy: 'admiratio',
                institution: 'Hand Inc',
                level: 'highschool',
                startAt: Utils\Utils::parseDateTime('1992-11-28T20:23:20.311Z'),
            ),
        ],
        emails: [
            new Shared\AtsEmail(
                email: 'alyce.rempel@outlook.com',
                name: 'Alyce Rempel',
                type: Shared\AtsEmailType::Home,
            ),
        ],
        experiences: [
            new Shared\AtsCandidateExperience(
                companyName: 'Mayert - Rohan',
                description: 'Demonstro surgo sperno ustulo usitas curtus tactus consequuntur carpo.',
                endAt: Utils\Utils::parseDateTime('1974-03-01T17:02:58.824Z'),
                isCurrent: false,
                startAt: Utils\Utils::parseDateTime('1999-09-21T22:12:51.663Z'),
                title: 'Central Response Designer',
            ),
            new Shared\AtsCandidateExperience(
                companyName: 'Buckridge and Sons',
                description: 'Conscendo ipsa ara avaritia amplus.',
                endAt: Utils\Utils::parseDateTime('2004-10-14T14:01:00.717Z'),
                isCurrent: true,
                startAt: Utils\Utils::parseDateTime('1996-12-15T04:12:04.582Z'),
                title: 'Principal Brand Strategist',
            ),
        ],
        firstName: 'Alyce',
        hasDoNotContact: true,
        id: '82c8335a-e630-44a1-a225-c82fc201f1fb',
        imageUrl: 'https://avatars.githubusercontent.com/u/99913246',
        isPrivate: false,
        jobIds: [],
        lastName: 'Rempel',
        linkUrls: [
            'https://www.linkedin.com/in/alyce-rempel',
        ],
        metadata: [
            new Shared\AtsMetadata(
                extraData: [

                ],
                format: Shared\AtsMetadataFormat::Text,
                id: 'da37287a-77e6-4e63-b355-c932cd3e16e2',
                namespace: 'custom',
                slug: 'custom_field',
                value: 'sperno',
            ),
        ],
        name: 'Alyce Rempel',
        origin: Shared\Origin::Agency,
        skills: [
            'vobis',
            'acquiro',
        ],
        sources: [
            'tripudio',
            'volup',
        ],
        summary: 'Laboriosam comitatus teres doloribus canonicus considero tersus adsuesco toties clam. Vulgo vesco venio absorbeo attonbitus complectus amor admitto occaecati. Curo deorsum conspergo ultio considero.',
        tags: [
            'alo',
        ],
        telephones: [
            new Shared\AtsTelephone(
                telephone: '(251) 489-6457',
                type: Shared\AtsTelephoneType::Mobile,
            ),
        ],
        title: 'Internal Paradigm Consultant',
        updatedAt: Utils\Utils::parseDateTime('2024-05-09T05:10:38.619Z'),
        webUrl: 'https://light-meander.com/',
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->candidate->patchAtsCandidate(
    request: $request
);

if ($response->atsCandidate !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `$request`                                                                                 | [Operations\PatchAtsCandidateRequest](../../Models/Operations/PatchAtsCandidateRequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |

### Response

**[?Operations\PatchAtsCandidateResponse](../../Models/Operations/PatchAtsCandidateResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## removeAtsCandidate

Deletes the AtsCandidate identified by `id`.

### Example Usage

<!-- UsageSnippet language="php" operationID="removeAtsCandidate" method="delete" path="/ats/{connection_id}/candidate/{id}" -->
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

$request = new Operations\RemoveAtsCandidateRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->candidate->removeAtsCandidate(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `$request`                                                                                   | [Operations\RemoveAtsCandidateRequest](../../Models/Operations/RemoveAtsCandidateRequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |

### Response

**[?Operations\RemoveAtsCandidateResponse](../../Models/Operations/RemoveAtsCandidateResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updateAtsCandidate

Updates the AtsCandidate identified by `id`. Provide the unified AtsCandidate fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="updateAtsCandidate" method="put" path="/ats/{connection_id}/candidate/{id}" example="ats_candidate" -->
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

$request = new Operations\UpdateAtsCandidateRequest(
    atsCandidate: new Shared\AtsCandidate(
        address: new Shared\PropertyAtsCandidateAddress(
            address1: '699 Legros Falls',
            city: 'New Albertoboro',
            countryCode: 'US',
            postalCode: '85550-0688',
            region: 'Minnesota',
            regionCode: 'WY',
        ),
        companyName: 'Doyle-Kutch LLC',
        createdAt: Utils\Utils::parseDateTime('2023-10-16T05:42:56.049Z'),
        dateOfBirth: Utils\Utils::parseDateTime('1994-07-05T19:48:57.631Z'),
        education: [
            new Shared\AtsCandidateEducation(
                degree: 'decide wise',
                endAt: Utils\Utils::parseDateTime('1978-04-14T07:58:36.326Z'),
                fieldOfStudy: 'cui',
                institution: 'Kutch, Flatley and Schumm',
                level: 'phd',
                startAt: Utils\Utils::parseDateTime('1994-06-09T13:31:39.059Z'),
            ),
            new Shared\AtsCandidateEducation(
                degree: 'ironclad where',
                endAt: Utils\Utils::parseDateTime('1989-09-06T03:32:39.901Z'),
                fieldOfStudy: 'admiratio',
                institution: 'Hand Inc',
                level: 'highschool',
                startAt: Utils\Utils::parseDateTime('1992-11-28T20:23:20.311Z'),
            ),
        ],
        emails: [
            new Shared\AtsEmail(
                email: 'alyce.rempel@outlook.com',
                name: 'Alyce Rempel',
                type: Shared\AtsEmailType::Home,
            ),
        ],
        experiences: [
            new Shared\AtsCandidateExperience(
                companyName: 'Mayert - Rohan',
                description: 'Demonstro surgo sperno ustulo usitas curtus tactus consequuntur carpo.',
                endAt: Utils\Utils::parseDateTime('1974-03-01T17:02:58.824Z'),
                isCurrent: false,
                startAt: Utils\Utils::parseDateTime('1999-09-21T22:12:51.663Z'),
                title: 'Central Response Designer',
            ),
            new Shared\AtsCandidateExperience(
                companyName: 'Buckridge and Sons',
                description: 'Conscendo ipsa ara avaritia amplus.',
                endAt: Utils\Utils::parseDateTime('2004-10-14T14:01:00.717Z'),
                isCurrent: true,
                startAt: Utils\Utils::parseDateTime('1996-12-15T04:12:04.582Z'),
                title: 'Principal Brand Strategist',
            ),
        ],
        firstName: 'Alyce',
        hasDoNotContact: true,
        id: '82c8335a-e630-44a1-a225-c82fc201f1fb',
        imageUrl: 'https://avatars.githubusercontent.com/u/99913246',
        isPrivate: false,
        jobIds: [],
        lastName: 'Rempel',
        linkUrls: [
            'https://www.linkedin.com/in/alyce-rempel',
        ],
        metadata: [
            new Shared\AtsMetadata(
                extraData: [

                ],
                format: Shared\AtsMetadataFormat::Text,
                id: 'da37287a-77e6-4e63-b355-c932cd3e16e2',
                namespace: 'custom',
                slug: 'custom_field',
                value: 'sperno',
            ),
        ],
        name: 'Alyce Rempel',
        origin: Shared\Origin::Agency,
        skills: [
            'vobis',
            'acquiro',
        ],
        sources: [
            'tripudio',
            'volup',
        ],
        summary: 'Laboriosam comitatus teres doloribus canonicus considero tersus adsuesco toties clam. Vulgo vesco venio absorbeo attonbitus complectus amor admitto occaecati. Curo deorsum conspergo ultio considero.',
        tags: [
            'alo',
        ],
        telephones: [
            new Shared\AtsTelephone(
                telephone: '(251) 489-6457',
                type: Shared\AtsTelephoneType::Mobile,
            ),
        ],
        title: 'Internal Paradigm Consultant',
        updatedAt: Utils\Utils::parseDateTime('2024-05-09T05:10:38.619Z'),
        webUrl: 'https://light-meander.com/',
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->candidate->updateAtsCandidate(
    request: $request
);

if ($response->atsCandidate !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `$request`                                                                                   | [Operations\UpdateAtsCandidateRequest](../../Models/Operations/UpdateAtsCandidateRequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |

### Response

**[?Operations\UpdateAtsCandidateResponse](../../Models/Operations/UpdateAtsCandidateResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |