# Employee

## Overview

### Available Operations

* [createHrisEmployee](#createhrisemployee) - Create an employee
* [getHrisEmployee](#gethrisemployee) - Retrieve an employee
* [listHrisEmployees](#listhrisemployees) - List all employees
* [patchHrisEmployee](#patchhrisemployee) - Update an employee
* [removeHrisEmployee](#removehrisemployee) - Remove an employee
* [updateHrisEmployee](#updatehrisemployee) - Update an employee

## createHrisEmployee

Creates a HrisEmployee. Provide the unified HrisEmployee fields in the request body; they are mapped to the provider's API. Returns the created HrisEmployee.

### Example Usage

<!-- UsageSnippet language="php" operationID="createHrisEmployee" method="post" path="/hris/{connection_id}/employee" example="hris_employee" -->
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

$request = new Operations\CreateHrisEmployeeRequest(
    hrisEmployee: new Shared\HrisEmployee(
        address: new Shared\PropertyHrisEmployeeAddress(
            address1: '2702 Orlo Lake',
            address2: 'Apt. 163',
            city: 'Emardton',
            countryCode: 'US',
            postalCode: '84400-1711',
            region: 'California',
            regionCode: 'AZ',
        ),
        bio: 'awareness supporter, grad',
        compensation: [
            new Shared\HrisCompensation(
                amount: 152000,
                currency: 'USD',
                frequency: Shared\HrisCompensationFrequency::Year,
                notes: 'Tergeo laborum laboriosam tutis.',
                startAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
                type: Shared\HrisCompensationType::Hourly,
            ),
        ],
        createdAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
        currency: 'USD',
        dateOfBirth: Utils\Utils::parseDateTime('2001-04-22'),
        emails: [
            new Shared\HrisEmail(
                email: 'milo.padberg@known-petal.com',
                type: Shared\HrisEmailType::Work,
            ),
        ],
        employeeNumber: 'Ot169CGuCk',
        employmentStatus: Shared\EmploymentStatus::Active,
        employmentType: Shared\HrisEmployeeEmploymentType::PartTime,
        firstName: 'Milo',
        flsaStatus: Shared\FlsaStatus::Exempt,
        gender: Shared\HrisEmployeeGender::Intersex,
        hasMfa: false,
        hiredAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
        id: 'be6e6098-f9c0-4de6-821c-376b03342789',
        imageUrl: 'https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/85.jpg',
        isI9Verified: false,
        jobLevel: 'Intermediate',
        languageLocale: 'in',
        lastName: 'Padberg',
        locations: [],
        maritalStatus: Shared\HrisEmployeeMaritalStatus::Married,
        metadata: [
            new Shared\HrisMetadata(
                extraData: [
                    'display_name' => 'Custom Property',
                ],
                format: Shared\HrisMetadataFormat::Text,
                id: '0f95db4a-9778-4e1e-9651-443ebcf34386',
                namespace: 'custom',
                slug: 'custom_property',
                value: 'celo',
            ),
        ],
        name: 'Milo Padberg',
        payFrequency: Shared\PayFrequency::Week,
        pronouns: 'she/her',
        relationships: [
            new Shared\HrisEmployeerelationship(
                emails: [
                    new Shared\HrisEmail(
                        email: 'oscar.padberg@gmail.com',
                    ),
                ],
                name: 'Oscar Padberg',
                type: Shared\HrisEmployeerelationshipType::Sibling,
            ),
            new Shared\HrisEmployeerelationship(
                emails: [
                    new Shared\HrisEmail(
                        email: 'norene.padberg@outlook.com',
                    ),
                ],
                name: 'Norene Padberg',
                type: Shared\HrisEmployeerelationshipType::Other,
            ),
        ],
        salutation: 'Mr.',
        seniorityStartedAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
        serviceStartedAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
        ssnSin: '578-43-0805',
        storageQuotaAllocated: 1590710,
        storageQuotaAvailable: 7688906,
        storageQuotaUsed: 952356,
        telephones: [
            new Shared\HrisTelephone(
                telephone: '(980) 337-0594',
                type: Shared\HrisTelephoneType::Fax,
            ),
        ],
        timeoffDaysTotal: 17,
        timeoffDaysUsed: 9,
        timezone: 'Europe/Ljubljana',
        title: 'Corporate Functionality Executive',
        updatedAt: Utils\Utils::parseDateTime('2023-03-24T01:12:04.353Z'),
        visas: [
            new Shared\HrisVisa(
                countryCode: 'GB',
                expiresAt: Utils\Utils::parseDateTime('2024-12-12'),
                issuedAt: Utils\Utils::parseDateTime('2019-09-16'),
                number: '5IAUGV7U7',
                originalType: 'L-1',
                status: Shared\HrisVisaStatus::Active,
                type: Shared\HrisVisaType::Visa,
            ),
        ],
    ),
    connectionId: '<id>',
);

$response = $sdk->employee->createHrisEmployee(
    request: $request
);

if ($response->hrisEmployee !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `$request`                                                                                   | [Operations\CreateHrisEmployeeRequest](../../Models/Operations/CreateHrisEmployeeRequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |

### Response

**[?Operations\CreateHrisEmployeeResponse](../../Models/Operations/CreateHrisEmployeeResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getHrisEmployee

Retrieves a single HrisEmployee by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getHrisEmployee" method="get" path="/hris/{connection_id}/employee/{id}" -->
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

$request = new Operations\GetHrisEmployeeRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->employee->getHrisEmployee(
    request: $request
);

if ($response->hrisEmployee !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `$request`                                                                             | [Operations\GetHrisEmployeeRequest](../../Models/Operations/GetHrisEmployeeRequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |

### Response

**[?Operations\GetHrisEmployeeResponse](../../Models/Operations/GetHrisEmployeeResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listHrisEmployees

Returns a list of HrisEmployees. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listHrisEmployees" method="get" path="/hris/{connection_id}/employee" -->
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

$request = new Operations\ListHrisEmployeesRequest(
    connectionId: '<id>',
);

$response = $sdk->employee->listHrisEmployees(
    request: $request
);

if ($response->hrisEmployees !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `$request`                                                                                 | [Operations\ListHrisEmployeesRequest](../../Models/Operations/ListHrisEmployeesRequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |

### Response

**[?Operations\ListHrisEmployeesResponse](../../Models/Operations/ListHrisEmployeesResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchHrisEmployee

Updates the HrisEmployee identified by `id`. Provide the unified HrisEmployee fields to change in the request body.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchHrisEmployee" method="patch" path="/hris/{connection_id}/employee/{id}" example="hris_employee" -->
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

$request = new Operations\PatchHrisEmployeeRequest(
    hrisEmployee: new Shared\HrisEmployee(
        address: new Shared\PropertyHrisEmployeeAddress(
            address1: '2702 Orlo Lake',
            address2: 'Apt. 163',
            city: 'Emardton',
            countryCode: 'US',
            postalCode: '84400-1711',
            region: 'California',
            regionCode: 'AZ',
        ),
        bio: 'awareness supporter, grad',
        compensation: [
            new Shared\HrisCompensation(
                amount: 152000,
                currency: 'USD',
                frequency: Shared\HrisCompensationFrequency::Year,
                notes: 'Tergeo laborum laboriosam tutis.',
                startAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
                type: Shared\HrisCompensationType::Hourly,
            ),
        ],
        createdAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
        currency: 'USD',
        dateOfBirth: Utils\Utils::parseDateTime('2001-04-22'),
        emails: [
            new Shared\HrisEmail(
                email: 'milo.padberg@known-petal.com',
                type: Shared\HrisEmailType::Work,
            ),
        ],
        employeeNumber: 'Ot169CGuCk',
        employmentStatus: Shared\EmploymentStatus::Active,
        employmentType: Shared\HrisEmployeeEmploymentType::PartTime,
        firstName: 'Milo',
        flsaStatus: Shared\FlsaStatus::Exempt,
        gender: Shared\HrisEmployeeGender::Intersex,
        hasMfa: false,
        hiredAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
        id: 'cfe50442-0af7-4f93-a580-3ccb91301fdd',
        imageUrl: 'https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/85.jpg',
        isI9Verified: false,
        jobLevel: 'Intermediate',
        languageLocale: 'in',
        lastName: 'Padberg',
        locations: [],
        maritalStatus: Shared\HrisEmployeeMaritalStatus::Married,
        metadata: [
            new Shared\HrisMetadata(
                extraData: [
                    'display_name' => 'Custom Property',
                ],
                format: Shared\HrisMetadataFormat::Text,
                id: '663b9ae0-c1f9-4b5b-8fb2-c77b2724b577',
                namespace: 'custom',
                slug: 'custom_property',
                value: 'celo',
            ),
        ],
        name: 'Milo Padberg',
        payFrequency: Shared\PayFrequency::Week,
        pronouns: 'she/her',
        relationships: [
            new Shared\HrisEmployeerelationship(
                emails: [
                    new Shared\HrisEmail(
                        email: 'oscar.padberg@gmail.com',
                    ),
                ],
                name: 'Oscar Padberg',
                type: Shared\HrisEmployeerelationshipType::Sibling,
            ),
            new Shared\HrisEmployeerelationship(
                emails: [
                    new Shared\HrisEmail(
                        email: 'norene.padberg@outlook.com',
                    ),
                ],
                name: 'Norene Padberg',
                type: Shared\HrisEmployeerelationshipType::Other,
            ),
        ],
        salutation: 'Mr.',
        seniorityStartedAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
        serviceStartedAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
        ssnSin: '578-43-0805',
        storageQuotaAllocated: 1590710,
        storageQuotaAvailable: 7688906,
        storageQuotaUsed: 952356,
        telephones: [
            new Shared\HrisTelephone(
                telephone: '(980) 337-0594',
                type: Shared\HrisTelephoneType::Fax,
            ),
        ],
        timeoffDaysTotal: 17,
        timeoffDaysUsed: 9,
        timezone: 'Europe/Ljubljana',
        title: 'Corporate Functionality Executive',
        updatedAt: Utils\Utils::parseDateTime('2023-03-24T01:12:04.367Z'),
        visas: [
            new Shared\HrisVisa(
                countryCode: 'GB',
                expiresAt: Utils\Utils::parseDateTime('2024-12-12'),
                issuedAt: Utils\Utils::parseDateTime('2019-09-16'),
                number: '5IAUGV7U7',
                originalType: 'L-1',
                status: Shared\HrisVisaStatus::Active,
                type: Shared\HrisVisaType::Visa,
            ),
        ],
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->employee->patchHrisEmployee(
    request: $request
);

if ($response->hrisEmployee !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `$request`                                                                                 | [Operations\PatchHrisEmployeeRequest](../../Models/Operations/PatchHrisEmployeeRequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |

### Response

**[?Operations\PatchHrisEmployeeResponse](../../Models/Operations/PatchHrisEmployeeResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## removeHrisEmployee

Deletes the HrisEmployee identified by `id`.

### Example Usage

<!-- UsageSnippet language="php" operationID="removeHrisEmployee" method="delete" path="/hris/{connection_id}/employee/{id}" -->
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

$request = new Operations\RemoveHrisEmployeeRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->employee->removeHrisEmployee(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `$request`                                                                                   | [Operations\RemoveHrisEmployeeRequest](../../Models/Operations/RemoveHrisEmployeeRequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |

### Response

**[?Operations\RemoveHrisEmployeeResponse](../../Models/Operations/RemoveHrisEmployeeResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updateHrisEmployee

Updates the HrisEmployee identified by `id`. Provide the unified HrisEmployee fields to change in the request body.

### Example Usage

<!-- UsageSnippet language="php" operationID="updateHrisEmployee" method="put" path="/hris/{connection_id}/employee/{id}" example="hris_employee" -->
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

$request = new Operations\UpdateHrisEmployeeRequest(
    hrisEmployee: new Shared\HrisEmployee(
        address: new Shared\PropertyHrisEmployeeAddress(
            address1: '2702 Orlo Lake',
            address2: 'Apt. 163',
            city: 'Emardton',
            countryCode: 'US',
            postalCode: '84400-1711',
            region: 'California',
            regionCode: 'AZ',
        ),
        bio: 'awareness supporter, grad',
        compensation: [
            new Shared\HrisCompensation(
                amount: 152000,
                currency: 'USD',
                frequency: Shared\HrisCompensationFrequency::Year,
                notes: 'Tergeo laborum laboriosam tutis.',
                startAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
                type: Shared\HrisCompensationType::Hourly,
            ),
        ],
        createdAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
        currency: 'USD',
        dateOfBirth: Utils\Utils::parseDateTime('2001-04-22'),
        emails: [
            new Shared\HrisEmail(
                email: 'milo.padberg@known-petal.com',
                type: Shared\HrisEmailType::Work,
            ),
        ],
        employeeNumber: 'Ot169CGuCk',
        employmentStatus: Shared\EmploymentStatus::Active,
        employmentType: Shared\HrisEmployeeEmploymentType::PartTime,
        firstName: 'Milo',
        flsaStatus: Shared\FlsaStatus::Exempt,
        gender: Shared\HrisEmployeeGender::Intersex,
        hasMfa: false,
        hiredAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
        id: 'cfe50442-0af7-4f93-a580-3ccb91301fdd',
        imageUrl: 'https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/85.jpg',
        isI9Verified: false,
        jobLevel: 'Intermediate',
        languageLocale: 'in',
        lastName: 'Padberg',
        locations: [],
        maritalStatus: Shared\HrisEmployeeMaritalStatus::Married,
        metadata: [
            new Shared\HrisMetadata(
                extraData: [
                    'display_name' => 'Custom Property',
                ],
                format: Shared\HrisMetadataFormat::Text,
                id: '663b9ae0-c1f9-4b5b-8fb2-c77b2724b577',
                namespace: 'custom',
                slug: 'custom_property',
                value: 'celo',
            ),
        ],
        name: 'Milo Padberg',
        payFrequency: Shared\PayFrequency::Week,
        pronouns: 'she/her',
        relationships: [
            new Shared\HrisEmployeerelationship(
                emails: [
                    new Shared\HrisEmail(
                        email: 'oscar.padberg@gmail.com',
                    ),
                ],
                name: 'Oscar Padberg',
                type: Shared\HrisEmployeerelationshipType::Sibling,
            ),
            new Shared\HrisEmployeerelationship(
                emails: [
                    new Shared\HrisEmail(
                        email: 'norene.padberg@outlook.com',
                    ),
                ],
                name: 'Norene Padberg',
                type: Shared\HrisEmployeerelationshipType::Other,
            ),
        ],
        salutation: 'Mr.',
        seniorityStartedAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
        serviceStartedAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
        ssnSin: '578-43-0805',
        storageQuotaAllocated: 1590710,
        storageQuotaAvailable: 7688906,
        storageQuotaUsed: 952356,
        telephones: [
            new Shared\HrisTelephone(
                telephone: '(980) 337-0594',
                type: Shared\HrisTelephoneType::Fax,
            ),
        ],
        timeoffDaysTotal: 17,
        timeoffDaysUsed: 9,
        timezone: 'Europe/Ljubljana',
        title: 'Corporate Functionality Executive',
        updatedAt: Utils\Utils::parseDateTime('2023-03-24T01:12:04.367Z'),
        visas: [
            new Shared\HrisVisa(
                countryCode: 'GB',
                expiresAt: Utils\Utils::parseDateTime('2024-12-12'),
                issuedAt: Utils\Utils::parseDateTime('2019-09-16'),
                number: '5IAUGV7U7',
                originalType: 'L-1',
                status: Shared\HrisVisaStatus::Active,
                type: Shared\HrisVisaType::Visa,
            ),
        ],
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->employee->updateHrisEmployee(
    request: $request
);

if ($response->hrisEmployee !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `$request`                                                                                   | [Operations\UpdateHrisEmployeeRequest](../../Models/Operations/UpdateHrisEmployeeRequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |

### Response

**[?Operations\UpdateHrisEmployeeResponse](../../Models/Operations/UpdateHrisEmployeeResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |