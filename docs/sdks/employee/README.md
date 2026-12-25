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

Creates a HrisEmployee. Provide the unified HrisEmployee fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created HrisEmployee.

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
            address1: '1636 Anissa Circle',
            address2: 'Suite 844',
            city: 'North Breanneberg',
            countryCode: 'US',
            postalCode: '18978',
            region: 'South Dakota',
            regionCode: 'MN',
        ),
        bio: 'sushi devotee, singer',
        compensation: [
            new Shared\HrisCompensation(
                amount: 139000,
                currency: 'USD',
                frequency: Shared\HrisCompensationFrequency::Year,
                notes: 'Soleo.',
                startAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
                type: Shared\HrisCompensationType::Hourly,
            ),
        ],
        createdAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
        currency: 'USD',
        dateOfBirth: Utils\Utils::parseDateTime('1989-02-27'),
        emails: [
            new Shared\HrisEmail(
                email: 'milo.padberg@known-petal.com',
                type: Shared\HrisEmailType::Work,
            ),
        ],
        employeeNumber: '3qaL1eiPnL',
        employmentStatus: Shared\EmploymentStatus::Active,
        employmentType: Shared\HrisEmployeeEmploymentType::Intern,
        ethnicity: 'Two or More Races',
        firstName: 'Milo',
        flsaStatus: Shared\FlsaStatus::NonExempt,
        gender: Shared\HrisEmployeeGender::Trans,
        hasMfa: false,
        hiredAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
        id: '97b50904-0093-4852-b858-3f58e58070ad',
        imageUrl: 'https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/male/512/52.jpg',
        isI9Verified: false,
        jobLevel: 'Intermediate',
        languageLocale: 'en',
        lastName: 'Padberg',
        locations: [],
        maritalStatus: Shared\HrisEmployeeMaritalStatus::Single,
        metadata: [
            new Shared\HrisMetadata(
                extraData: [
                    'display_name' => 'Custom Property',
                ],
                format: Shared\HrisMetadataFormat::Text,
                id: '8bd355fc-5a04-4de3-a4d6-feb462c48500',
                namespace: 'custom',
                slug: 'custom_property',
                value: 'abundans',
            ),
        ],
        name: 'Milo Padberg',
        payFrequency: Shared\PayFrequency::Biweekly,
        pronouns: 'he/him',
        relationships: [],
        salutation: 'Miss',
        seniorityStartedAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
        serviceStartedAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
        skills: [
            new Shared\HrisSkill(
                level: 'Advanced',
                name: 'Customer Service',
            ),
        ],
        ssnSin: '755-85-7843',
        storageQuotaAllocated: 1546194,
        storageQuotaAvailable: 4136055,
        storageQuotaUsed: 993805,
        telephones: [
            new Shared\HrisTelephone(
                telephone: '(980) 337-0594',
                type: Shared\HrisTelephoneType::Work,
            ),
            new Shared\HrisTelephone(
                telephone: '(840) 216-6463',
                type: Shared\HrisTelephoneType::Work,
            ),
        ],
        timeoffDaysTotal: 17,
        timeoffDaysUsed: 11,
        timezone: 'America/Nome',
        title: 'Corporate Functionality Executive',
        updatedAt: Utils\Utils::parseDateTime('2023-12-05T05:55:02.256Z'),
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

Returns a list of HrisEmployees. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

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

Updates the HrisEmployee identified by `id`. Provide the unified HrisEmployee fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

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
            address1: '1636 Anissa Circle',
            address2: 'Suite 844',
            city: 'North Breanneberg',
            countryCode: 'US',
            postalCode: '18978',
            region: 'South Dakota',
            regionCode: 'MN',
        ),
        bio: 'sushi devotee, singer',
        compensation: [
            new Shared\HrisCompensation(
                amount: 139000,
                currency: 'USD',
                frequency: Shared\HrisCompensationFrequency::Year,
                notes: 'Soleo.',
                startAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
                type: Shared\HrisCompensationType::Hourly,
            ),
        ],
        createdAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
        currency: 'USD',
        dateOfBirth: Utils\Utils::parseDateTime('1989-02-27'),
        emails: [
            new Shared\HrisEmail(
                email: 'milo.padberg@known-petal.com',
                type: Shared\HrisEmailType::Work,
            ),
        ],
        employeeNumber: '3qaL1eiPnL',
        employmentStatus: Shared\EmploymentStatus::Active,
        employmentType: Shared\HrisEmployeeEmploymentType::Intern,
        ethnicity: 'Two or More Races',
        firstName: 'Milo',
        flsaStatus: Shared\FlsaStatus::NonExempt,
        gender: Shared\HrisEmployeeGender::Trans,
        hasMfa: false,
        hiredAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
        id: 'c0404038-43f7-496d-b70c-cf1cea93e118',
        imageUrl: 'https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/male/512/52.jpg',
        isI9Verified: false,
        jobLevel: 'Intermediate',
        languageLocale: 'en',
        lastName: 'Padberg',
        locations: [],
        maritalStatus: Shared\HrisEmployeeMaritalStatus::Single,
        metadata: [
            new Shared\HrisMetadata(
                extraData: [
                    'display_name' => 'Custom Property',
                ],
                format: Shared\HrisMetadataFormat::Text,
                id: '16465575-4d38-49a2-80c4-49c011fe8f0c',
                namespace: 'custom',
                slug: 'custom_property',
                value: 'abundans',
            ),
        ],
        name: 'Milo Padberg',
        payFrequency: Shared\PayFrequency::Biweekly,
        pronouns: 'he/him',
        relationships: [],
        salutation: 'Miss',
        seniorityStartedAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
        serviceStartedAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
        skills: [
            new Shared\HrisSkill(
                level: 'Advanced',
                name: 'Customer Service',
            ),
        ],
        ssnSin: '755-85-7843',
        storageQuotaAllocated: 1546194,
        storageQuotaAvailable: 4136055,
        storageQuotaUsed: 993805,
        telephones: [
            new Shared\HrisTelephone(
                telephone: '(980) 337-0594',
                type: Shared\HrisTelephoneType::Work,
            ),
            new Shared\HrisTelephone(
                telephone: '(840) 216-6463',
                type: Shared\HrisTelephoneType::Work,
            ),
        ],
        timeoffDaysTotal: 17,
        timeoffDaysUsed: 11,
        timezone: 'America/Nome',
        title: 'Corporate Functionality Executive',
        updatedAt: Utils\Utils::parseDateTime('2023-12-05T05:55:02.281Z'),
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

Updates the HrisEmployee identified by `id`. Provide the unified HrisEmployee fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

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
            address1: '1636 Anissa Circle',
            address2: 'Suite 844',
            city: 'North Breanneberg',
            countryCode: 'US',
            postalCode: '18978',
            region: 'South Dakota',
            regionCode: 'MN',
        ),
        bio: 'sushi devotee, singer',
        compensation: [
            new Shared\HrisCompensation(
                amount: 139000,
                currency: 'USD',
                frequency: Shared\HrisCompensationFrequency::Year,
                notes: 'Soleo.',
                startAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
                type: Shared\HrisCompensationType::Hourly,
            ),
        ],
        createdAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
        currency: 'USD',
        dateOfBirth: Utils\Utils::parseDateTime('1989-02-27'),
        emails: [
            new Shared\HrisEmail(
                email: 'milo.padberg@known-petal.com',
                type: Shared\HrisEmailType::Work,
            ),
        ],
        employeeNumber: '3qaL1eiPnL',
        employmentStatus: Shared\EmploymentStatus::Active,
        employmentType: Shared\HrisEmployeeEmploymentType::Intern,
        ethnicity: 'Two or More Races',
        firstName: 'Milo',
        flsaStatus: Shared\FlsaStatus::NonExempt,
        gender: Shared\HrisEmployeeGender::Trans,
        hasMfa: false,
        hiredAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
        id: 'c0404038-43f7-496d-b70c-cf1cea93e118',
        imageUrl: 'https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/male/512/52.jpg',
        isI9Verified: false,
        jobLevel: 'Intermediate',
        languageLocale: 'en',
        lastName: 'Padberg',
        locations: [],
        maritalStatus: Shared\HrisEmployeeMaritalStatus::Single,
        metadata: [
            new Shared\HrisMetadata(
                extraData: [
                    'display_name' => 'Custom Property',
                ],
                format: Shared\HrisMetadataFormat::Text,
                id: '16465575-4d38-49a2-80c4-49c011fe8f0c',
                namespace: 'custom',
                slug: 'custom_property',
                value: 'abundans',
            ),
        ],
        name: 'Milo Padberg',
        payFrequency: Shared\PayFrequency::Biweekly,
        pronouns: 'he/him',
        relationships: [],
        salutation: 'Miss',
        seniorityStartedAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
        serviceStartedAt: Utils\Utils::parseDateTime('2019-09-16T15:08:53.262Z'),
        skills: [
            new Shared\HrisSkill(
                level: 'Advanced',
                name: 'Customer Service',
            ),
        ],
        ssnSin: '755-85-7843',
        storageQuotaAllocated: 1546194,
        storageQuotaAvailable: 4136055,
        storageQuotaUsed: 993805,
        telephones: [
            new Shared\HrisTelephone(
                telephone: '(980) 337-0594',
                type: Shared\HrisTelephoneType::Work,
            ),
            new Shared\HrisTelephone(
                telephone: '(840) 216-6463',
                type: Shared\HrisTelephoneType::Work,
            ),
        ],
        timeoffDaysTotal: 17,
        timeoffDaysUsed: 11,
        timezone: 'America/Nome',
        title: 'Corporate Functionality Executive',
        updatedAt: Utils\Utils::parseDateTime('2023-12-05T05:55:02.281Z'),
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