# Property

## Overview

### Available Operations

* [createAnalyticsProperty](#createanalyticsproperty) - Create a property
* [createPropertyBuilding](#createpropertybuilding) - Create a building
* [createPropertyCharge](#createpropertycharge) - Create a charge
* [createPropertyConversation](#createpropertyconversation) - Create a conversation
* [createPropertyGuest](#createpropertyguest) - Create a guest
* [createPropertyLease](#createpropertylease) - Create a lease
* [createPropertyListing](#createpropertylisting) - Create a listing
* [createPropertyPayment](#createpropertypayment) - Create a payment
* [createPropertyProspect](#createpropertyprospect) - Create a prospect
* [createPropertyQuote](#createpropertyquote) - Create a quote
* [createPropertyReservation](#createpropertyreservation) - Create a reservation
* [createPropertyResident](#createpropertyresident) - Create a resident
* [createPropertyUnit](#createpropertyunit) - Create an unit
* [createPropertyWorkorder](#createpropertyworkorder) - Create a workorder
* [getAnalyticsProperty](#getanalyticsproperty) - Retrieve a property
* [getPropertyBuilding](#getpropertybuilding) - Retrieve a building
* [getPropertyCharge](#getpropertycharge) - Retrieve a charge
* [getPropertyConversation](#getpropertyconversation) - Retrieve a conversation
* [getPropertyGuest](#getpropertyguest) - Retrieve a guest
* [getPropertyLease](#getpropertylease) - Retrieve a lease
* [getPropertyListing](#getpropertylisting) - Retrieve a listing
* [getPropertyPayment](#getpropertypayment) - Retrieve a payment
* [getPropertyProspect](#getpropertyprospect) - Retrieve a prospect
* [getPropertyRateplan](#getpropertyrateplan) - Retrieve a rateplan
* [getPropertyReservation](#getpropertyreservation) - Retrieve a reservation
* [getPropertyResident](#getpropertyresident) - Retrieve a resident
* [getPropertyReview](#getpropertyreview) - Retrieve a review
* [getPropertyUnit](#getpropertyunit) - Retrieve an unit
* [getPropertyUnittype](#getpropertyunittype) - Retrieve an unittype
* [getPropertyWorkorder](#getpropertyworkorder) - Retrieve a workorder
* [listAnalyticsProperties](#listanalyticsproperties) - List all properties
* [listPropertyAvailabilities](#listpropertyavailabilities) - List all availabilities
* [listPropertyBuildings](#listpropertybuildings) - List all buildings
* [listPropertyCharges](#listpropertycharges) - List all charges
* [listPropertyConversations](#listpropertyconversations) - List all conversations
* [listPropertyGuests](#listpropertyguests) - List all guests
* [listPropertyLeases](#listpropertyleases) - List all leases
* [listPropertyListings](#listpropertylistings) - List all listings
* [listPropertyPayments](#listpropertypayments) - List all payments
* [listPropertyProspects](#listpropertyprospects) - List all prospects
* [listPropertyRateplans](#listpropertyrateplans) - List all rateplans
* [listPropertyReservations](#listpropertyreservations) - List all reservations
* [listPropertyResidents](#listpropertyresidents) - List all residents
* [listPropertyReviews](#listpropertyreviews) - List all reviews
* [listPropertyUnits](#listpropertyunits) - List all units
* [listPropertyUnittypes](#listpropertyunittypes) - List all unittypes
* [listPropertyWorkorders](#listpropertyworkorders) - List all workorders
* [patchAnalyticsProperty](#patchanalyticsproperty) - Update a property
* [patchPropertyBuilding](#patchpropertybuilding) - Update a building
* [patchPropertyCharge](#patchpropertycharge) - Update a charge
* [patchPropertyGuest](#patchpropertyguest) - Update a guest
* [patchPropertyLease](#patchpropertylease) - Update a lease
* [patchPropertyListing](#patchpropertylisting) - Update a listing
* [patchPropertyPayment](#patchpropertypayment) - Update a payment
* [patchPropertyProspect](#patchpropertyprospect) - Update a prospect
* [patchPropertyReservation](#patchpropertyreservation) - Update a reservation
* [patchPropertyResident](#patchpropertyresident) - Update a resident
* [patchPropertyReview](#patchpropertyreview) - Update a review
* [patchPropertyUnit](#patchpropertyunit) - Update an unit
* [patchPropertyWorkorder](#patchpropertyworkorder) - Update a workorder
* [removeAnalyticsProperty](#removeanalyticsproperty) - Remove a property
* [removePropertyBuilding](#removepropertybuilding) - Remove a building
* [removePropertyCharge](#removepropertycharge) - Remove a charge
* [removePropertyGuest](#removepropertyguest) - Remove a guest
* [removePropertyLease](#removepropertylease) - Remove a lease
* [removePropertyListing](#removepropertylisting) - Remove a listing
* [removePropertyPayment](#removepropertypayment) - Remove a payment
* [removePropertyProspect](#removepropertyprospect) - Remove a prospect
* [removePropertyReservation](#removepropertyreservation) - Remove a reservation
* [removePropertyResident](#removepropertyresident) - Remove a resident
* [removePropertyUnit](#removepropertyunit) - Remove an unit
* [removePropertyWorkorder](#removepropertyworkorder) - Remove a workorder
* [updateAnalyticsProperty](#updateanalyticsproperty) - Update a property
* [updatePropertyBuilding](#updatepropertybuilding) - Update a building
* [updatePropertyCharge](#updatepropertycharge) - Update a charge
* [updatePropertyGuest](#updatepropertyguest) - Update a guest
* [updatePropertyLease](#updatepropertylease) - Update a lease
* [updatePropertyListing](#updatepropertylisting) - Update a listing
* [updatePropertyPayment](#updatepropertypayment) - Update a payment
* [updatePropertyProspect](#updatepropertyprospect) - Update a prospect
* [updatePropertyReservation](#updatepropertyreservation) - Update a reservation
* [updatePropertyResident](#updatepropertyresident) - Update a resident
* [updatePropertyReview](#updatepropertyreview) - Update a review
* [updatePropertyUnit](#updatepropertyunit) - Update an unit
* [updatePropertyWorkorder](#updatepropertyworkorder) - Update a workorder

## createAnalyticsProperty

Creates a AnalyticsProperty. Provide the unified AnalyticsProperty fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AnalyticsProperty.

### Example Usage

<!-- UsageSnippet language="php" operationID="createAnalyticsProperty" method="post" path="/analytics/{connection_id}/property" example="analytics_property" -->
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

$request = new Operations\CreateAnalyticsPropertyRequest(
    analyticsProperty: new Shared\AnalyticsProperty(
        createdAt: Utils\Utils::parseDateTime('2021-09-05T19:04:58.430Z'),
        currency: 'USD',
        id: 'fd80728d-64b8-4aa3-8506-f15f948e27eb',
        name: 'Graham - Glover',
        timezone: 'UTC',
        updatedAt: Utils\Utils::parseDateTime('2021-09-15T03:45:17.090Z'),
    ),
    connectionId: '<id>',
);

$response = $sdk->property->createAnalyticsProperty(
    request: $request
);

if ($response->analyticsProperty !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `$request`                                                                                             | [Operations\CreateAnalyticsPropertyRequest](../../Models/Operations/CreateAnalyticsPropertyRequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |

### Response

**[?Operations\CreateAnalyticsPropertyResponse](../../Models/Operations/CreateAnalyticsPropertyResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## createPropertyBuilding

Creates a PropertyBuilding. Provide the unified PropertyBuilding fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyBuilding.

### Example Usage

<!-- UsageSnippet language="php" operationID="createPropertyBuilding" method="post" path="/property/{connection_id}/building" example="property_building" -->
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

$request = new Operations\CreatePropertyBuildingRequest(
    propertyBuilding: new Shared\PropertyBuilding(
        address: new Shared\PropertyPropertyBuildingAddress(
            address1: '29067 West Street',
            city: 'West Noemy',
            country: 'United States',
            countryCode: 'US',
            postalCode: '72912-3359',
            region: 'Arkansas',
            regionCode: 'NJ',
        ),
        createdAt: Utils\Utils::parseDateTime('2023-05-07T18:53:59.761Z'),
        description: 'Auctus asporto deserunt uredo vae adsidue mollitia laboriosam temeritas cerno. Venustas maiores consectetur. Cito somnus provident.',
        emails: [
            new Shared\PropertyEmail(
                email: 'Nathan_Walter@gmail.com',
                type: Shared\PropertyEmailType::Work,
            ),
        ],
        id: '0958082a-9b03-45f6-8fe3-fe662cb4da88',
        imageUrls: [
            'https://picsum.photos/seed/iKwTH/3933/54',
        ],
        isActive: false,
        latitude: -57.9167,
        longitude: 167.1389,
        metadata: [],
        name: 'Murphy Ways Lofts',
        telephones: [
            new Shared\PropertyTelephone(
                telephone: '+19309710348',
                type: Shared\PropertyTelephoneType::Work,
            ),
        ],
        timezone: 'America/Los_Angeles',
        type: Shared\PropertyBuildingType::Student,
        unitCount: 132,
        updatedAt: Utils\Utils::parseDateTime('2026-10-07T15:52:04.952Z'),
        yearBuilt: 1963,
    ),
    connectionId: '<id>',
);

$response = $sdk->property->createPropertyBuilding(
    request: $request
);

if ($response->propertyBuilding !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\CreatePropertyBuildingRequest](../../Models/Operations/CreatePropertyBuildingRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\CreatePropertyBuildingResponse](../../Models/Operations/CreatePropertyBuildingResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## createPropertyCharge

Creates a PropertyCharge. Provide the unified PropertyCharge fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyCharge.

### Example Usage

<!-- UsageSnippet language="php" operationID="createPropertyCharge" method="post" path="/property/{connection_id}/charge" example="property_charge" -->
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

$request = new Operations\CreatePropertyChargeRequest(
    propertyCharge: new Shared\PropertyCharge(
        balanceAmount: 2174,
        createdAt: Utils\Utils::parseDateTime('2020-02-13T15:06:35.052Z'),
        currency: 'USD',
        dueAt: Utils\Utils::parseDateTime('2023-06-13T08:54:02.758Z'),
        id: '8078c08d-e316-48b9-8754-0685ae15531a',
        isRecurring: true,
        metadata: [],
        name: 'Rent',
        postedAt: Utils\Utils::parseDateTime('2023-06-13T08:54:02.758Z'),
        totalAmount: 2174,
        type: Shared\PropertyChargeType::Rent,
        updatedAt: Utils\Utils::parseDateTime('2021-08-08T22:32:18.277Z'),
    ),
    connectionId: '<id>',
);

$response = $sdk->property->createPropertyCharge(
    request: $request
);

if ($response->propertyCharge !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `$request`                                                                                       | [Operations\CreatePropertyChargeRequest](../../Models/Operations/CreatePropertyChargeRequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |

### Response

**[?Operations\CreatePropertyChargeResponse](../../Models/Operations/CreatePropertyChargeResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## createPropertyConversation

Creates a PropertyConversation. Provide the unified PropertyConversation fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyConversation.

### Example Usage

<!-- UsageSnippet language="php" operationID="createPropertyConversation" method="post" path="/property/{connection_id}/conversation" example="property_conversation" -->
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

$request = new Operations\CreatePropertyConversationRequest(
    propertyConversation: new Shared\PropertyConversation(
        createdAt: Utils\Utils::parseDateTime('2022-06-20T00:02:46.530Z'),
        guestName: 'Maida Funk',
        id: '535ed13a-15eb-480e-af64-fa4410062c01',
        isUnread: false,
        messages: [
            new Shared\PropertyMessage(
                attachments: [],
                createdAt: Utils\Utils::parseDateTime('2025-05-27T13:14:01.308Z'),
                id: '76ebf1fe-d480-4389-afd6-fd33acb16fec',
                isAutomatic: false,
                message: 'Sophismata admitto colo.',
                senderName: 'Maida Funk',
                senderType: Shared\SenderType::Guest,
            ),
            new Shared\PropertyMessage(
                attachments: [],
                createdAt: Utils\Utils::parseDateTime('2026-06-22T15:13:30.674Z'),
                id: '998a774a-2889-4ec8-b1cb-e40543888e55',
                message: 'Aufero torrens tonsor aequitas torqueo curiositas cimentarius repellendus auditor.',
                senderName: 'Alysson Sanford',
                senderType: Shared\SenderType::Host,
            ),
        ],
        metadata: [],
        source: 'Airbnb',
        updatedAt: Utils\Utils::parseDateTime('2026-06-22T15:13:30.674Z'),
    ),
    connectionId: '<id>',
);

$response = $sdk->property->createPropertyConversation(
    request: $request
);

if ($response->propertyConversation !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                    | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `$request`                                                                                                   | [Operations\CreatePropertyConversationRequest](../../Models/Operations/CreatePropertyConversationRequest.md) | :heavy_check_mark:                                                                                           | The request object to use for the request.                                                                   |

### Response

**[?Operations\CreatePropertyConversationResponse](../../Models/Operations/CreatePropertyConversationResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## createPropertyGuest

Creates a PropertyGuest. Provide the unified PropertyGuest fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyGuest.

### Example Usage

<!-- UsageSnippet language="php" operationID="createPropertyGuest" method="post" path="/property/{connection_id}/guest" example="property_guest" -->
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

$request = new Operations\CreatePropertyGuestRequest(
    propertyGuest: new Shared\PropertyGuest(
        address: new Shared\PropertyPropertyGuestAddress(
            address1: '5781 Jules Rest',
            city: 'Brandiborough',
            country: 'Uruguay',
            countryCode: 'IS',
            postalCode: '29167',
            region: 'Mississippi',
        ),
        companyName: 'Hettinger - Lockman',
        createdAt: Utils\Utils::parseDateTime('2021-10-17T05:59:05.070Z'),
        emails: [
            new Shared\PropertyEmail(
                email: 'ed.pacocha@icloud.com',
                type: Shared\PropertyEmailType::Home,
            ),
        ],
        firstName: 'Ed',
        id: '8df01066-4b3d-4cf6-b8af-5eda80e05392',
        imageUrl: 'https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/48.jpg',
        language: 'es',
        lastName: 'Pacocha',
        metadata: [],
        name: 'Ed Pacocha',
        nationality: 'AW',
        notes: 'Officia cinis corrumpo conspergo delibero contra bos repellat.',
        telephones: [
            new Shared\PropertyTelephone(
                telephone: '+14843285877',
                type: Shared\PropertyTelephoneType::Mobile,
            ),
        ],
        updatedAt: Utils\Utils::parseDateTime('2025-08-12T08:07:32.619Z'),
    ),
    connectionId: '<id>',
);

$response = $sdk->property->createPropertyGuest(
    request: $request
);

if ($response->propertyGuest !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\CreatePropertyGuestRequest](../../Models/Operations/CreatePropertyGuestRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\CreatePropertyGuestResponse](../../Models/Operations/CreatePropertyGuestResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## createPropertyLease

Creates a PropertyLease. Provide the unified PropertyLease fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyLease.

### Example Usage

<!-- UsageSnippet language="php" operationID="createPropertyLease" method="post" path="/property/{connection_id}/lease" example="property_lease" -->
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

$request = new Operations\CreatePropertyLeaseRequest(
    propertyLease: new Shared\PropertyLease(
        balanceAmount: 0,
        createdAt: Utils\Utils::parseDateTime('2023-06-18T17:26:45.443Z'),
        currency: 'USD',
        endAt: Utils\Utils::parseDateTime('2023-10-11T17:49:50.467Z'),
        id: '7071c2ba-9253-46df-b72a-7dc0cbf8c20a',
        isMonthToMonth: true,
        metadata: [],
        moveInAt: Utils\Utils::parseDateTime('2022-10-11T17:49:50.467Z'),
        notes: 'Ascisco aliquam vulariter brevis amissio.',
        rentAmount: 974,
        startAt: Utils\Utils::parseDateTime('2022-10-11T17:49:50.467Z'),
        status: Shared\PropertyLeaseStatus::Active,
        updatedAt: Utils\Utils::parseDateTime('2024-01-27T08:17:44.104Z'),
    ),
    connectionId: '<id>',
);

$response = $sdk->property->createPropertyLease(
    request: $request
);

if ($response->propertyLease !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\CreatePropertyLeaseRequest](../../Models/Operations/CreatePropertyLeaseRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\CreatePropertyLeaseResponse](../../Models/Operations/CreatePropertyLeaseResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## createPropertyListing

Creates a PropertyListing. Provide the unified PropertyListing fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyListing.

### Example Usage

<!-- UsageSnippet language="php" operationID="createPropertyListing" method="post" path="/property/{connection_id}/listing" example="property_listing" -->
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

$request = new Operations\CreatePropertyListingRequest(
    propertyListing: new Shared\PropertyListing(
        address: new Shared\PropertyPropertyListingAddress(
            address1: '7424 1st Avenue',
            city: 'Porterville',
            country: 'United States',
            countryCode: 'US',
            postalCode: '95594-3059',
            region: 'Louisiana',
            regionCode: 'ID',
        ),
        amenities: [
            'Wifi',
            'Kitchen',
            'Free parking',
        ],
        bathrooms: 1,
        bedrooms: 4,
        beds: 8,
        channels: [
            new Shared\PropertyChannel(
                name: 'Booking.com',
                webUrl: 'https://gentle-flat.name',
            ),
        ],
        checkInEndTime: '22:00',
        checkInStartTime: '15:00',
        checkOutTime: '11:00',
        cleaningFeeAmount: 134,
        createdAt: Utils\Utils::parseDateTime('2021-01-08T09:27:35.485Z'),
        currency: 'USD',
        description: 'Cruentus demoror censura caveo sponte statim. Cursim angulus arbitro barba summopere subnecto curto vulticulus comparo surgo. Carmen deputo defluo abscido conatus arbustum sequi abbas complectus demum.',
        houseRules: 'No smoking. No parties or events.',
        id: '0f1e4c73-b90a-4ef4-ba80-b57a656c6fcb',
        imageUrls: [
            'https://picsum.photos/seed/cCdY57x3Vw/2822/2061',
            'https://picsum.photos/seed/nH6zsBCr/1004/2259',
        ],
        latitude: -73.4369,
        longitude: 97.314,
        maxNights: 15,
        maxOccupancy: 5,
        metadata: [],
        minNights: 1,
        name: 'ironclad Loft',
        rating: 4.9,
        reviewCount: 343,
        startPriceAmount: 470,
        timezone: 'America/Los_Angeles',
        type: Shared\PropertyListingType::Room,
        updatedAt: Utils\Utils::parseDateTime('2026-10-29T11:57:00.080Z'),
        webUrl: 'https://oval-junior.info',
    ),
    connectionId: '<id>',
);

$response = $sdk->property->createPropertyListing(
    request: $request
);

if ($response->propertyListing !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `$request`                                                                                         | [Operations\CreatePropertyListingRequest](../../Models/Operations/CreatePropertyListingRequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |

### Response

**[?Operations\CreatePropertyListingResponse](../../Models/Operations/CreatePropertyListingResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## createPropertyPayment

Creates a PropertyPayment. Provide the unified PropertyPayment fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyPayment.

### Example Usage

<!-- UsageSnippet language="php" operationID="createPropertyPayment" method="post" path="/property/{connection_id}/payment" example="property_payment" -->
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

$request = new Operations\CreatePropertyPaymentRequest(
    propertyPayment: new Shared\PropertyPayment(
        createdAt: Utils\Utils::parseDateTime('2021-04-12T17:20:54.352Z'),
        currency: 'USD',
        id: 'f7441775-48a3-4535-aee9-48d7f8f5c67d',
        metadata: [],
        method: Shared\Method::DebitCard,
        notes: 'Velum sequi sumptus acquiro totus cruciamentum conscendo dolor cruciamentum.',
        paidAt: Utils\Utils::parseDateTime('2023-12-18T07:11:07.579Z'),
        status: Shared\PropertyPaymentStatus::Other,
        totalAmount: 4484,
        updatedAt: Utils\Utils::parseDateTime('2021-12-24T02:16:15.969Z'),
    ),
    connectionId: '<id>',
);

$response = $sdk->property->createPropertyPayment(
    request: $request
);

if ($response->propertyPayment !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `$request`                                                                                         | [Operations\CreatePropertyPaymentRequest](../../Models/Operations/CreatePropertyPaymentRequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |

### Response

**[?Operations\CreatePropertyPaymentResponse](../../Models/Operations/CreatePropertyPaymentResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## createPropertyProspect

Creates a PropertyProspect. Provide the unified PropertyProspect fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyProspect.

### Example Usage

<!-- UsageSnippet language="php" operationID="createPropertyProspect" method="post" path="/property/{connection_id}/prospect" example="property_prospect" -->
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

$request = new Operations\CreatePropertyProspectRequest(
    propertyProspect: new Shared\PropertyProspect(
        createdAt: Utils\Utils::parseDateTime('2020-10-31T22:28:29.008Z'),
        currency: 'USD',
        desiredMoveInAt: Utils\Utils::parseDateTime('2024-01-28T11:44:15.995Z'),
        emails: [
            new Shared\PropertyEmail(
                email: 'kristian.howe@outlook.com',
                type: Shared\PropertyEmailType::Home,
            ),
        ],
        firstName: 'Kristian',
        id: 'faef2d8a-0d9b-4284-b071-e247157ad69a',
        lastName: 'Howe',
        maxRentAmount: 1113,
        metadata: [],
        name: 'Kristian Howe',
        source: 'Walk-in',
        status: Shared\PropertyProspectStatus::Leased,
        telephones: [
            new Shared\PropertyTelephone(
                telephone: '+12616412510',
                type: Shared\PropertyTelephoneType::Mobile,
            ),
        ],
        updatedAt: Utils\Utils::parseDateTime('2026-11-17T17:42:15.289Z'),
    ),
    connectionId: '<id>',
);

$response = $sdk->property->createPropertyProspect(
    request: $request
);

if ($response->propertyProspect !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\CreatePropertyProspectRequest](../../Models/Operations/CreatePropertyProspectRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\CreatePropertyProspectResponse](../../Models/Operations/CreatePropertyProspectResponse.md)**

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
        endAt: Utils\Utils::parseDateTime('2027-01-06'),
        guests: 2,
        id: '06e322dd-9e38-453c-8b6e-b7fe0788cc37',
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
        startAt: Utils\Utils::parseDateTime('2026-12-28'),
        totalAmount: 1981.8,
    ),
    connectionId: '<id>',
);

$response = $sdk->property->createPropertyQuote(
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

## createPropertyReservation

Creates a PropertyReservation. Provide the unified PropertyReservation fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyReservation.

### Example Usage

<!-- UsageSnippet language="php" operationID="createPropertyReservation" method="post" path="/property/{connection_id}/reservation" example="property_reservation" -->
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

$request = new Operations\CreatePropertyReservationRequest(
    propertyReservation: new Shared\PropertyReservation(
        adults: 4,
        balanceAmount: 2181.6,
        children: 2,
        confirmationCode: 'TDDQ88ZYCY',
        createdAt: Utils\Utils::parseDateTime('2022-06-03T01:40:03.655Z'),
        currency: 'USD',
        endAt: Utils\Utils::parseDateTime('2022-10-06T17:17:08.838Z'),
        estimatedDepartureTime: '10:00',
        guestEmail: 'mariam.metz@hotmail.com',
        guestName: 'Mariam Metz',
        guests: 6,
        id: '998f8bb0-6ef5-4c44-a626-c590f4fe5e23',
        lineItems: [
            new Shared\PropertyLineitem(
                amount: 1980,
                description: '11 nights',
                isMandatory: true,
                name: 'Accommodation',
                type: Shared\PropertyLineitemType::Base,
            ),
            new Shared\PropertyLineitem(
                amount: 162,
                isMandatory: true,
                name: 'Cleaning fee',
                type: Shared\PropertyLineitemType::Fee,
            ),
            new Shared\PropertyLineitem(
                amount: 237.6,
                isMandatory: true,
                name: 'Lodging tax',
                type: Shared\PropertyLineitemType::Tax,
            ),
            new Shared\PropertyLineitem(
                amount: -198,
                isMandatory: false,
                name: 'Weekly discount',
                type: Shared\PropertyLineitemType::Discount,
            ),
        ],
        metadata: [],
        nights: 11,
        notes: 'Volva quas trepide vae earum temptatio tertius dedico adfectus veniam.',
        paidAmount: 0,
        pets: 1,
        source: 'Vrbo',
        startAt: Utils\Utils::parseDateTime('2022-09-25T17:17:08.838Z'),
        status: Shared\PropertyReservationStatus::Pending,
        totalAmount: 2181.6,
        updatedAt: Utils\Utils::parseDateTime('2022-11-22T00:37:42.001Z'),
        webUrl: 'https://winged-lox.name/',
    ),
    connectionId: '<id>',
);

$response = $sdk->property->createPropertyReservation(
    request: $request
);

if ($response->propertyReservation !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                                 | [Operations\CreatePropertyReservationRequest](../../Models/Operations/CreatePropertyReservationRequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |

### Response

**[?Operations\CreatePropertyReservationResponse](../../Models/Operations/CreatePropertyReservationResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## createPropertyResident

Creates a PropertyResident. Provide the unified PropertyResident fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyResident.

### Example Usage

<!-- UsageSnippet language="php" operationID="createPropertyResident" method="post" path="/property/{connection_id}/resident" example="property_resident" -->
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

$request = new Operations\CreatePropertyResidentRequest(
    propertyResident: new Shared\PropertyResident(
        balanceAmount: 1150,
        createdAt: Utils\Utils::parseDateTime('2020-07-09T03:49:17.269Z'),
        currency: 'USD',
        emails: [
            new Shared\PropertyEmail(
                email: 'sallie.daniel@hotmail.com',
                type: Shared\PropertyEmailType::Home,
            ),
        ],
        firstName: 'Sallie',
        id: 'abf3ab85-343f-42a3-ad78-c772ad78c39c',
        lastName: 'Daniel',
        metadata: [],
        moveInAt: Utils\Utils::parseDateTime('2022-12-15T17:17:10.101Z'),
        name: 'Sallie Daniel',
        notes: 'Ait canto arguo optio ventus adiuvo odio abeo.',
        status: Shared\PropertyResidentStatus::Other,
        telephones: [
            new Shared\PropertyTelephone(
                telephone: '+13365370073',
                type: Shared\PropertyTelephoneType::Mobile,
            ),
        ],
        type: Shared\PropertyResidentType::CoResident,
        updatedAt: Utils\Utils::parseDateTime('2022-01-01T16:10:37.597Z'),
    ),
    connectionId: '<id>',
);

$response = $sdk->property->createPropertyResident(
    request: $request
);

if ($response->propertyResident !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\CreatePropertyResidentRequest](../../Models/Operations/CreatePropertyResidentRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\CreatePropertyResidentResponse](../../Models/Operations/CreatePropertyResidentResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## createPropertyUnit

Creates a PropertyUnit. Provide the unified PropertyUnit fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyUnit.

### Example Usage

<!-- UsageSnippet language="php" operationID="createPropertyUnit" method="post" path="/property/{connection_id}/unit" example="property_unit" -->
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

$request = new Operations\CreatePropertyUnitRequest(
    propertyUnit: new Shared\PropertyUnit(
        amenities: [
            'Dishwasher',
            'In-unit laundry',
            'Balcony',
        ],
        bathrooms: 3,
        bedrooms: 2,
        createdAt: Utils\Utils::parseDateTime('2022-05-30T23:01:41.452Z'),
        currency: 'USD',
        description: 'Conqueror optio vix fuga voveo.',
        floor: '2',
        id: 'aae4c4e3-7e5b-4cec-95b8-9954c22a938c',
        imageUrls: [],
        isAvailable: false,
        marketRentAmount: 3829,
        metadata: [],
        name: '1946',
        squareFeet: 598,
        status: Shared\PropertyUnitStatus::Unavailable,
        updatedAt: Utils\Utils::parseDateTime('2026-04-27T00:11:17.711Z'),
    ),
    connectionId: '<id>',
);

$response = $sdk->property->createPropertyUnit(
    request: $request
);

if ($response->propertyUnit !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `$request`                                                                                   | [Operations\CreatePropertyUnitRequest](../../Models/Operations/CreatePropertyUnitRequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |

### Response

**[?Operations\CreatePropertyUnitResponse](../../Models/Operations/CreatePropertyUnitResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## createPropertyWorkorder

Creates a PropertyWorkorder. Provide the unified PropertyWorkorder fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyWorkorder.

### Example Usage

<!-- UsageSnippet language="php" operationID="createPropertyWorkorder" method="post" path="/property/{connection_id}/workorder" example="property_workorder" -->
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

$request = new Operations\CreatePropertyWorkorderRequest(
    propertyWorkorder: new Shared\PropertyWorkorder(
        category: 'General',
        completedAt: Utils\Utils::parseDateTime('2021-12-16T07:43:06.944Z'),
        costAmount: 1363,
        createdAt: Utils\Utils::parseDateTime('2020-02-29T13:01:14.602Z'),
        currency: 'USD',
        description: 'Substantia confido accommodo verumtamen valetudo numquam.',
        dueAt: Utils\Utils::parseDateTime('2024-01-05T21:50:39.334Z'),
        id: 'f39f3a64-5918-414d-8b64-4bbbb7aeddbb',
        isEntryPermitted: false,
        metadata: [],
        name: 'Broken dishwasher',
        priority: Shared\Priority::High,
        scheduledAt: Utils\Utils::parseDateTime('2024-01-02T03:43:37.840Z'),
        status: Shared\PropertyWorkorderStatus::Completed,
        updatedAt: Utils\Utils::parseDateTime('2020-11-29T07:58:28.247Z'),
    ),
    connectionId: '<id>',
);

$response = $sdk->property->createPropertyWorkorder(
    request: $request
);

if ($response->propertyWorkorder !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `$request`                                                                                             | [Operations\CreatePropertyWorkorderRequest](../../Models/Operations/CreatePropertyWorkorderRequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |

### Response

**[?Operations\CreatePropertyWorkorderResponse](../../Models/Operations/CreatePropertyWorkorderResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getAnalyticsProperty

Retrieves a single AnalyticsProperty by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getAnalyticsProperty" method="get" path="/analytics/{connection_id}/property/{id}" -->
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

$request = new Operations\GetAnalyticsPropertyRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->getAnalyticsProperty(
    request: $request
);

if ($response->analyticsProperty !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `$request`                                                                                       | [Operations\GetAnalyticsPropertyRequest](../../Models/Operations/GetAnalyticsPropertyRequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |

### Response

**[?Operations\GetAnalyticsPropertyResponse](../../Models/Operations/GetAnalyticsPropertyResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getPropertyBuilding

Retrieves a single PropertyBuilding by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getPropertyBuilding" method="get" path="/property/{connection_id}/building/{id}" -->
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

$request = new Operations\GetPropertyBuildingRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->getPropertyBuilding(
    request: $request
);

if ($response->propertyBuilding !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\GetPropertyBuildingRequest](../../Models/Operations/GetPropertyBuildingRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\GetPropertyBuildingResponse](../../Models/Operations/GetPropertyBuildingResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getPropertyCharge

Retrieves a single PropertyCharge by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getPropertyCharge" method="get" path="/property/{connection_id}/charge/{id}" -->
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

$request = new Operations\GetPropertyChargeRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->getPropertyCharge(
    request: $request
);

if ($response->propertyCharge !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `$request`                                                                                 | [Operations\GetPropertyChargeRequest](../../Models/Operations/GetPropertyChargeRequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |

### Response

**[?Operations\GetPropertyChargeResponse](../../Models/Operations/GetPropertyChargeResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getPropertyConversation

Retrieves a single PropertyConversation by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getPropertyConversation" method="get" path="/property/{connection_id}/conversation/{id}" -->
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

$request = new Operations\GetPropertyConversationRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->getPropertyConversation(
    request: $request
);

if ($response->propertyConversation !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `$request`                                                                                             | [Operations\GetPropertyConversationRequest](../../Models/Operations/GetPropertyConversationRequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |

### Response

**[?Operations\GetPropertyConversationResponse](../../Models/Operations/GetPropertyConversationResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getPropertyGuest

Retrieves a single PropertyGuest by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getPropertyGuest" method="get" path="/property/{connection_id}/guest/{id}" -->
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

$request = new Operations\GetPropertyGuestRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->getPropertyGuest(
    request: $request
);

if ($response->propertyGuest !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `$request`                                                                               | [Operations\GetPropertyGuestRequest](../../Models/Operations/GetPropertyGuestRequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |

### Response

**[?Operations\GetPropertyGuestResponse](../../Models/Operations/GetPropertyGuestResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getPropertyLease

Retrieves a single PropertyLease by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getPropertyLease" method="get" path="/property/{connection_id}/lease/{id}" -->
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

$request = new Operations\GetPropertyLeaseRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->getPropertyLease(
    request: $request
);

if ($response->propertyLease !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `$request`                                                                               | [Operations\GetPropertyLeaseRequest](../../Models/Operations/GetPropertyLeaseRequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |

### Response

**[?Operations\GetPropertyLeaseResponse](../../Models/Operations/GetPropertyLeaseResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getPropertyListing

Retrieves a single PropertyListing by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getPropertyListing" method="get" path="/property/{connection_id}/listing/{id}" -->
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

$request = new Operations\GetPropertyListingRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->getPropertyListing(
    request: $request
);

if ($response->propertyListing !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `$request`                                                                                   | [Operations\GetPropertyListingRequest](../../Models/Operations/GetPropertyListingRequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |

### Response

**[?Operations\GetPropertyListingResponse](../../Models/Operations/GetPropertyListingResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getPropertyPayment

Retrieves a single PropertyPayment by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getPropertyPayment" method="get" path="/property/{connection_id}/payment/{id}" -->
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

$request = new Operations\GetPropertyPaymentRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->getPropertyPayment(
    request: $request
);

if ($response->propertyPayment !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `$request`                                                                                   | [Operations\GetPropertyPaymentRequest](../../Models/Operations/GetPropertyPaymentRequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |

### Response

**[?Operations\GetPropertyPaymentResponse](../../Models/Operations/GetPropertyPaymentResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getPropertyProspect

Retrieves a single PropertyProspect by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getPropertyProspect" method="get" path="/property/{connection_id}/prospect/{id}" -->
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

$request = new Operations\GetPropertyProspectRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->getPropertyProspect(
    request: $request
);

if ($response->propertyProspect !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\GetPropertyProspectRequest](../../Models/Operations/GetPropertyProspectRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\GetPropertyProspectResponse](../../Models/Operations/GetPropertyProspectResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getPropertyRateplan

Retrieves a single PropertyRateplan by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getPropertyRateplan" method="get" path="/property/{connection_id}/rateplan/{id}" -->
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

$request = new Operations\GetPropertyRateplanRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->getPropertyRateplan(
    request: $request
);

if ($response->propertyRateplan !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\GetPropertyRateplanRequest](../../Models/Operations/GetPropertyRateplanRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\GetPropertyRateplanResponse](../../Models/Operations/GetPropertyRateplanResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getPropertyReservation

Retrieves a single PropertyReservation by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getPropertyReservation" method="get" path="/property/{connection_id}/reservation/{id}" -->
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

$request = new Operations\GetPropertyReservationRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->getPropertyReservation(
    request: $request
);

if ($response->propertyReservation !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\GetPropertyReservationRequest](../../Models/Operations/GetPropertyReservationRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\GetPropertyReservationResponse](../../Models/Operations/GetPropertyReservationResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getPropertyResident

Retrieves a single PropertyResident by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getPropertyResident" method="get" path="/property/{connection_id}/resident/{id}" -->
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

$request = new Operations\GetPropertyResidentRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->getPropertyResident(
    request: $request
);

if ($response->propertyResident !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\GetPropertyResidentRequest](../../Models/Operations/GetPropertyResidentRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\GetPropertyResidentResponse](../../Models/Operations/GetPropertyResidentResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getPropertyReview

Retrieves a single PropertyReview by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getPropertyReview" method="get" path="/property/{connection_id}/review/{id}" -->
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

$request = new Operations\GetPropertyReviewRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->getPropertyReview(
    request: $request
);

if ($response->propertyReview !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `$request`                                                                                 | [Operations\GetPropertyReviewRequest](../../Models/Operations/GetPropertyReviewRequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |

### Response

**[?Operations\GetPropertyReviewResponse](../../Models/Operations/GetPropertyReviewResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getPropertyUnit

Retrieves a single PropertyUnit by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getPropertyUnit" method="get" path="/property/{connection_id}/unit/{id}" -->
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

$request = new Operations\GetPropertyUnitRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->getPropertyUnit(
    request: $request
);

if ($response->propertyUnit !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `$request`                                                                             | [Operations\GetPropertyUnitRequest](../../Models/Operations/GetPropertyUnitRequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |

### Response

**[?Operations\GetPropertyUnitResponse](../../Models/Operations/GetPropertyUnitResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getPropertyUnittype

Retrieves a single PropertyUnittype by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getPropertyUnittype" method="get" path="/property/{connection_id}/unittype/{id}" -->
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

$request = new Operations\GetPropertyUnittypeRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->getPropertyUnittype(
    request: $request
);

if ($response->propertyUnittype !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\GetPropertyUnittypeRequest](../../Models/Operations/GetPropertyUnittypeRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\GetPropertyUnittypeResponse](../../Models/Operations/GetPropertyUnittypeResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## getPropertyWorkorder

Retrieves a single PropertyWorkorder by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="php" operationID="getPropertyWorkorder" method="get" path="/property/{connection_id}/workorder/{id}" -->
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

$request = new Operations\GetPropertyWorkorderRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->getPropertyWorkorder(
    request: $request
);

if ($response->propertyWorkorder !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `$request`                                                                                       | [Operations\GetPropertyWorkorderRequest](../../Models/Operations/GetPropertyWorkorderRequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |

### Response

**[?Operations\GetPropertyWorkorderResponse](../../Models/Operations/GetPropertyWorkorderResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listAnalyticsProperties

Returns a list of AnalyticsProperties. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listAnalyticsProperties" method="get" path="/analytics/{connection_id}/property" -->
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

$request = new Operations\ListAnalyticsPropertiesRequest(
    connectionId: '<id>',
);

$response = $sdk->property->listAnalyticsProperties(
    request: $request
);

if ($response->analyticsProperties !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `$request`                                                                                             | [Operations\ListAnalyticsPropertiesRequest](../../Models/Operations/ListAnalyticsPropertiesRequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |

### Response

**[?Operations\ListAnalyticsPropertiesResponse](../../Models/Operations/ListAnalyticsPropertiesResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listPropertyAvailabilities

Returns a list of PropertyAvailabilities. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listPropertyAvailabilities" method="get" path="/property/{connection_id}/availability" -->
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

$request = new Operations\ListPropertyAvailabilitiesRequest(
    connectionId: '<id>',
);

$response = $sdk->property->listPropertyAvailabilities(
    request: $request
);

if ($response->propertyAvailabilities !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                    | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `$request`                                                                                                   | [Operations\ListPropertyAvailabilitiesRequest](../../Models/Operations/ListPropertyAvailabilitiesRequest.md) | :heavy_check_mark:                                                                                           | The request object to use for the request.                                                                   |

### Response

**[?Operations\ListPropertyAvailabilitiesResponse](../../Models/Operations/ListPropertyAvailabilitiesResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listPropertyBuildings

Returns a list of PropertyBuildings. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listPropertyBuildings" method="get" path="/property/{connection_id}/building" -->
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

$request = new Operations\ListPropertyBuildingsRequest(
    connectionId: '<id>',
);

$response = $sdk->property->listPropertyBuildings(
    request: $request
);

if ($response->propertyBuildings !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `$request`                                                                                         | [Operations\ListPropertyBuildingsRequest](../../Models/Operations/ListPropertyBuildingsRequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |

### Response

**[?Operations\ListPropertyBuildingsResponse](../../Models/Operations/ListPropertyBuildingsResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listPropertyCharges

Returns a list of PropertyCharges. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listPropertyCharges" method="get" path="/property/{connection_id}/charge" -->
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

$request = new Operations\ListPropertyChargesRequest(
    connectionId: '<id>',
);

$response = $sdk->property->listPropertyCharges(
    request: $request
);

if ($response->propertyCharges !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\ListPropertyChargesRequest](../../Models/Operations/ListPropertyChargesRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\ListPropertyChargesResponse](../../Models/Operations/ListPropertyChargesResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listPropertyConversations

Returns a list of PropertyConversations. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listPropertyConversations" method="get" path="/property/{connection_id}/conversation" -->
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

$request = new Operations\ListPropertyConversationsRequest(
    connectionId: '<id>',
);

$response = $sdk->property->listPropertyConversations(
    request: $request
);

if ($response->propertyConversations !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                                 | [Operations\ListPropertyConversationsRequest](../../Models/Operations/ListPropertyConversationsRequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |

### Response

**[?Operations\ListPropertyConversationsResponse](../../Models/Operations/ListPropertyConversationsResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listPropertyGuests

Returns a list of PropertyGuests. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listPropertyGuests" method="get" path="/property/{connection_id}/guest" -->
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

$request = new Operations\ListPropertyGuestsRequest(
    connectionId: '<id>',
);

$response = $sdk->property->listPropertyGuests(
    request: $request
);

if ($response->propertyGuests !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `$request`                                                                                   | [Operations\ListPropertyGuestsRequest](../../Models/Operations/ListPropertyGuestsRequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |

### Response

**[?Operations\ListPropertyGuestsResponse](../../Models/Operations/ListPropertyGuestsResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listPropertyLeases

Returns a list of PropertyLeases. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listPropertyLeases" method="get" path="/property/{connection_id}/lease" -->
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

$request = new Operations\ListPropertyLeasesRequest(
    connectionId: '<id>',
);

$response = $sdk->property->listPropertyLeases(
    request: $request
);

if ($response->propertyLeases !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `$request`                                                                                   | [Operations\ListPropertyLeasesRequest](../../Models/Operations/ListPropertyLeasesRequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |

### Response

**[?Operations\ListPropertyLeasesResponse](../../Models/Operations/ListPropertyLeasesResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listPropertyListings

Returns a list of PropertyListings. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listPropertyListings" method="get" path="/property/{connection_id}/listing" -->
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

$request = new Operations\ListPropertyListingsRequest(
    connectionId: '<id>',
);

$response = $sdk->property->listPropertyListings(
    request: $request
);

if ($response->propertyListings !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `$request`                                                                                       | [Operations\ListPropertyListingsRequest](../../Models/Operations/ListPropertyListingsRequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |

### Response

**[?Operations\ListPropertyListingsResponse](../../Models/Operations/ListPropertyListingsResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listPropertyPayments

Returns a list of PropertyPayments. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listPropertyPayments" method="get" path="/property/{connection_id}/payment" -->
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

$request = new Operations\ListPropertyPaymentsRequest(
    connectionId: '<id>',
);

$response = $sdk->property->listPropertyPayments(
    request: $request
);

if ($response->propertyPayments !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `$request`                                                                                       | [Operations\ListPropertyPaymentsRequest](../../Models/Operations/ListPropertyPaymentsRequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |

### Response

**[?Operations\ListPropertyPaymentsResponse](../../Models/Operations/ListPropertyPaymentsResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listPropertyProspects

Returns a list of PropertyProspects. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listPropertyProspects" method="get" path="/property/{connection_id}/prospect" -->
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

$request = new Operations\ListPropertyProspectsRequest(
    connectionId: '<id>',
);

$response = $sdk->property->listPropertyProspects(
    request: $request
);

if ($response->propertyProspects !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `$request`                                                                                         | [Operations\ListPropertyProspectsRequest](../../Models/Operations/ListPropertyProspectsRequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |

### Response

**[?Operations\ListPropertyProspectsResponse](../../Models/Operations/ListPropertyProspectsResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listPropertyRateplans

Returns a list of PropertyRateplans. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listPropertyRateplans" method="get" path="/property/{connection_id}/rateplan" -->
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

$request = new Operations\ListPropertyRateplansRequest(
    connectionId: '<id>',
);

$response = $sdk->property->listPropertyRateplans(
    request: $request
);

if ($response->propertyRateplans !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `$request`                                                                                         | [Operations\ListPropertyRateplansRequest](../../Models/Operations/ListPropertyRateplansRequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |

### Response

**[?Operations\ListPropertyRateplansResponse](../../Models/Operations/ListPropertyRateplansResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listPropertyReservations

Returns a list of PropertyReservations. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listPropertyReservations" method="get" path="/property/{connection_id}/reservation" -->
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

$request = new Operations\ListPropertyReservationsRequest(
    connectionId: '<id>',
);

$response = $sdk->property->listPropertyReservations(
    request: $request
);

if ($response->propertyReservations !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                               | [Operations\ListPropertyReservationsRequest](../../Models/Operations/ListPropertyReservationsRequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |

### Response

**[?Operations\ListPropertyReservationsResponse](../../Models/Operations/ListPropertyReservationsResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listPropertyResidents

Returns a list of PropertyResidents. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listPropertyResidents" method="get" path="/property/{connection_id}/resident" -->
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

$request = new Operations\ListPropertyResidentsRequest(
    connectionId: '<id>',
);

$response = $sdk->property->listPropertyResidents(
    request: $request
);

if ($response->propertyResidents !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `$request`                                                                                         | [Operations\ListPropertyResidentsRequest](../../Models/Operations/ListPropertyResidentsRequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |

### Response

**[?Operations\ListPropertyResidentsResponse](../../Models/Operations/ListPropertyResidentsResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listPropertyReviews

Returns a list of PropertyReviews. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listPropertyReviews" method="get" path="/property/{connection_id}/review" -->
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

$request = new Operations\ListPropertyReviewsRequest(
    connectionId: '<id>',
);

$response = $sdk->property->listPropertyReviews(
    request: $request
);

if ($response->propertyReviews !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\ListPropertyReviewsRequest](../../Models/Operations/ListPropertyReviewsRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\ListPropertyReviewsResponse](../../Models/Operations/ListPropertyReviewsResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listPropertyUnits

Returns a list of PropertyUnits. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listPropertyUnits" method="get" path="/property/{connection_id}/unit" -->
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

$request = new Operations\ListPropertyUnitsRequest(
    connectionId: '<id>',
);

$response = $sdk->property->listPropertyUnits(
    request: $request
);

if ($response->propertyUnits !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `$request`                                                                                 | [Operations\ListPropertyUnitsRequest](../../Models/Operations/ListPropertyUnitsRequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |

### Response

**[?Operations\ListPropertyUnitsResponse](../../Models/Operations/ListPropertyUnitsResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listPropertyUnittypes

Returns a list of PropertyUnittypes. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listPropertyUnittypes" method="get" path="/property/{connection_id}/unittype" -->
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

$request = new Operations\ListPropertyUnittypesRequest(
    connectionId: '<id>',
);

$response = $sdk->property->listPropertyUnittypes(
    request: $request
);

if ($response->propertyUnittypes !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `$request`                                                                                         | [Operations\ListPropertyUnittypesRequest](../../Models/Operations/ListPropertyUnittypesRequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |

### Response

**[?Operations\ListPropertyUnittypesResponse](../../Models/Operations/ListPropertyUnittypesResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## listPropertyWorkorders

Returns a list of PropertyWorkorders. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="php" operationID="listPropertyWorkorders" method="get" path="/property/{connection_id}/workorder" -->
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

$request = new Operations\ListPropertyWorkordersRequest(
    connectionId: '<id>',
);

$response = $sdk->property->listPropertyWorkorders(
    request: $request
);

if ($response->propertyWorkorders !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\ListPropertyWorkordersRequest](../../Models/Operations/ListPropertyWorkordersRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\ListPropertyWorkordersResponse](../../Models/Operations/ListPropertyWorkordersResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchAnalyticsProperty

Updates the AnalyticsProperty identified by `id`. Provide the unified AnalyticsProperty fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchAnalyticsProperty" method="patch" path="/analytics/{connection_id}/property/{id}" example="analytics_property" -->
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

$request = new Operations\PatchAnalyticsPropertyRequest(
    analyticsProperty: new Shared\AnalyticsProperty(
        createdAt: Utils\Utils::parseDateTime('2021-09-05T19:04:58.430Z'),
        currency: 'USD',
        id: '63746ddf-363d-4dee-8bb7-81b89a1fdd4d',
        name: 'Graham - Glover',
        timezone: 'UTC',
        updatedAt: Utils\Utils::parseDateTime('2021-09-15T03:45:17.090Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->patchAnalyticsProperty(
    request: $request
);

if ($response->analyticsProperty !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\PatchAnalyticsPropertyRequest](../../Models/Operations/PatchAnalyticsPropertyRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\PatchAnalyticsPropertyResponse](../../Models/Operations/PatchAnalyticsPropertyResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchPropertyBuilding

Updates the PropertyBuilding identified by `id`. Provide the unified PropertyBuilding fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchPropertyBuilding" method="patch" path="/property/{connection_id}/building/{id}" example="property_building" -->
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

$request = new Operations\PatchPropertyBuildingRequest(
    propertyBuilding: new Shared\PropertyBuilding(
        address: new Shared\PropertyPropertyBuildingAddress(
            address1: '29067 West Street',
            city: 'West Noemy',
            country: 'United States',
            countryCode: 'US',
            postalCode: '72912-3359',
            region: 'Arkansas',
            regionCode: 'NJ',
        ),
        createdAt: Utils\Utils::parseDateTime('2023-05-07T18:53:59.761Z'),
        description: 'Auctus asporto deserunt uredo vae adsidue mollitia laboriosam temeritas cerno. Venustas maiores consectetur. Cito somnus provident.',
        emails: [
            new Shared\PropertyEmail(
                email: 'Nathan_Walter@gmail.com',
                type: Shared\PropertyEmailType::Work,
            ),
        ],
        id: 'ebc9415d-8a14-48c6-9e05-2d8634375982',
        imageUrls: [
            'https://picsum.photos/seed/iKwTH/3933/54',
        ],
        isActive: false,
        latitude: -57.9167,
        longitude: 167.1389,
        metadata: [],
        name: 'Murphy Ways Lofts',
        telephones: [
            new Shared\PropertyTelephone(
                telephone: '+19309710348',
                type: Shared\PropertyTelephoneType::Work,
            ),
        ],
        timezone: 'America/Los_Angeles',
        type: Shared\PropertyBuildingType::Student,
        unitCount: 132,
        updatedAt: Utils\Utils::parseDateTime('2026-10-07T15:52:04.963Z'),
        yearBuilt: 1963,
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->patchPropertyBuilding(
    request: $request
);

if ($response->propertyBuilding !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `$request`                                                                                         | [Operations\PatchPropertyBuildingRequest](../../Models/Operations/PatchPropertyBuildingRequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |

### Response

**[?Operations\PatchPropertyBuildingResponse](../../Models/Operations/PatchPropertyBuildingResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchPropertyCharge

Updates the PropertyCharge identified by `id`. Provide the unified PropertyCharge fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchPropertyCharge" method="patch" path="/property/{connection_id}/charge/{id}" example="property_charge" -->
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

$request = new Operations\PatchPropertyChargeRequest(
    propertyCharge: new Shared\PropertyCharge(
        balanceAmount: 2174,
        createdAt: Utils\Utils::parseDateTime('2020-02-13T15:06:35.052Z'),
        currency: 'USD',
        dueAt: Utils\Utils::parseDateTime('2023-06-13T08:54:02.758Z'),
        id: '4bf4d04d-3ee8-41b7-92ca-08246e633a4f',
        isRecurring: true,
        metadata: [],
        name: 'Rent',
        postedAt: Utils\Utils::parseDateTime('2023-06-13T08:54:02.758Z'),
        totalAmount: 2174,
        type: Shared\PropertyChargeType::Rent,
        updatedAt: Utils\Utils::parseDateTime('2021-08-08T22:32:18.279Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->patchPropertyCharge(
    request: $request
);

if ($response->propertyCharge !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\PatchPropertyChargeRequest](../../Models/Operations/PatchPropertyChargeRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\PatchPropertyChargeResponse](../../Models/Operations/PatchPropertyChargeResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchPropertyGuest

Updates the PropertyGuest identified by `id`. Provide the unified PropertyGuest fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchPropertyGuest" method="patch" path="/property/{connection_id}/guest/{id}" example="property_guest" -->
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

$request = new Operations\PatchPropertyGuestRequest(
    propertyGuest: new Shared\PropertyGuest(
        address: new Shared\PropertyPropertyGuestAddress(
            address1: '5781 Jules Rest',
            city: 'Brandiborough',
            country: 'Uruguay',
            countryCode: 'IS',
            postalCode: '29167',
            region: 'Mississippi',
        ),
        companyName: 'Hettinger - Lockman',
        createdAt: Utils\Utils::parseDateTime('2021-10-17T05:59:05.070Z'),
        emails: [
            new Shared\PropertyEmail(
                email: 'ed.pacocha@icloud.com',
                type: Shared\PropertyEmailType::Home,
            ),
        ],
        firstName: 'Ed',
        id: '4a6bf3bf-9934-4e18-8411-0e9b08b86a19',
        imageUrl: 'https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/48.jpg',
        language: 'es',
        lastName: 'Pacocha',
        metadata: [],
        name: 'Ed Pacocha',
        nationality: 'AW',
        notes: 'Officia cinis corrumpo conspergo delibero contra bos repellat.',
        telephones: [
            new Shared\PropertyTelephone(
                telephone: '+14843285877',
                type: Shared\PropertyTelephoneType::Mobile,
            ),
        ],
        updatedAt: Utils\Utils::parseDateTime('2025-08-12T08:07:32.628Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->patchPropertyGuest(
    request: $request
);

if ($response->propertyGuest !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `$request`                                                                                   | [Operations\PatchPropertyGuestRequest](../../Models/Operations/PatchPropertyGuestRequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |

### Response

**[?Operations\PatchPropertyGuestResponse](../../Models/Operations/PatchPropertyGuestResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchPropertyLease

Updates the PropertyLease identified by `id`. Provide the unified PropertyLease fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchPropertyLease" method="patch" path="/property/{connection_id}/lease/{id}" example="property_lease" -->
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

$request = new Operations\PatchPropertyLeaseRequest(
    propertyLease: new Shared\PropertyLease(
        balanceAmount: 0,
        createdAt: Utils\Utils::parseDateTime('2023-06-18T17:26:45.443Z'),
        currency: 'USD',
        endAt: Utils\Utils::parseDateTime('2023-10-11T17:49:50.467Z'),
        id: '24dbd596-28a0-4ed2-ad3a-35b98063a844',
        isMonthToMonth: true,
        metadata: [],
        moveInAt: Utils\Utils::parseDateTime('2022-10-11T17:49:50.467Z'),
        notes: 'Ascisco aliquam vulariter brevis amissio.',
        rentAmount: 974,
        startAt: Utils\Utils::parseDateTime('2022-10-11T17:49:50.467Z'),
        status: Shared\PropertyLeaseStatus::Active,
        updatedAt: Utils\Utils::parseDateTime('2024-01-27T08:17:44.105Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->patchPropertyLease(
    request: $request
);

if ($response->propertyLease !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `$request`                                                                                   | [Operations\PatchPropertyLeaseRequest](../../Models/Operations/PatchPropertyLeaseRequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |

### Response

**[?Operations\PatchPropertyLeaseResponse](../../Models/Operations/PatchPropertyLeaseResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchPropertyListing

Updates the PropertyListing identified by `id`. Provide the unified PropertyListing fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchPropertyListing" method="patch" path="/property/{connection_id}/listing/{id}" example="property_listing" -->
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

$request = new Operations\PatchPropertyListingRequest(
    propertyListing: new Shared\PropertyListing(
        address: new Shared\PropertyPropertyListingAddress(
            address1: '7424 1st Avenue',
            city: 'Porterville',
            country: 'United States',
            countryCode: 'US',
            postalCode: '95594-3059',
            region: 'Louisiana',
            regionCode: 'ID',
        ),
        amenities: [
            'Wifi',
            'Kitchen',
            'Free parking',
        ],
        bathrooms: 1,
        bedrooms: 4,
        beds: 8,
        channels: [
            new Shared\PropertyChannel(
                name: 'Booking.com',
                webUrl: 'https://gentle-flat.name',
            ),
        ],
        checkInEndTime: '22:00',
        checkInStartTime: '15:00',
        checkOutTime: '11:00',
        cleaningFeeAmount: 134,
        createdAt: Utils\Utils::parseDateTime('2021-01-08T09:27:35.485Z'),
        currency: 'USD',
        description: 'Cruentus demoror censura caveo sponte statim. Cursim angulus arbitro barba summopere subnecto curto vulticulus comparo surgo. Carmen deputo defluo abscido conatus arbustum sequi abbas complectus demum.',
        houseRules: 'No smoking. No parties or events.',
        id: 'd44b3229-8688-4f63-bc24-9e620ac13e13',
        imageUrls: [
            'https://picsum.photos/seed/cCdY57x3Vw/2822/2061',
            'https://picsum.photos/seed/nH6zsBCr/1004/2259',
        ],
        latitude: -73.4369,
        longitude: 97.314,
        maxNights: 15,
        maxOccupancy: 5,
        metadata: [],
        minNights: 1,
        name: 'ironclad Loft',
        rating: 4.9,
        reviewCount: 343,
        startPriceAmount: 470,
        timezone: 'America/Los_Angeles',
        type: Shared\PropertyListingType::Room,
        updatedAt: Utils\Utils::parseDateTime('2026-10-29T11:57:00.092Z'),
        webUrl: 'https://oval-junior.info',
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->patchPropertyListing(
    request: $request
);

if ($response->propertyListing !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `$request`                                                                                       | [Operations\PatchPropertyListingRequest](../../Models/Operations/PatchPropertyListingRequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |

### Response

**[?Operations\PatchPropertyListingResponse](../../Models/Operations/PatchPropertyListingResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchPropertyPayment

Updates the PropertyPayment identified by `id`. Provide the unified PropertyPayment fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchPropertyPayment" method="patch" path="/property/{connection_id}/payment/{id}" example="property_payment" -->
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

$request = new Operations\PatchPropertyPaymentRequest(
    propertyPayment: new Shared\PropertyPayment(
        createdAt: Utils\Utils::parseDateTime('2021-04-12T17:20:54.352Z'),
        currency: 'USD',
        id: '85a4b36f-0b16-4e94-aaa5-8d1f4585c8c3',
        metadata: [],
        method: Shared\Method::DebitCard,
        notes: 'Velum sequi sumptus acquiro totus cruciamentum conscendo dolor cruciamentum.',
        paidAt: Utils\Utils::parseDateTime('2023-12-18T07:11:07.579Z'),
        status: Shared\PropertyPaymentStatus::Other,
        totalAmount: 4484,
        updatedAt: Utils\Utils::parseDateTime('2021-12-24T02:16:15.970Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->patchPropertyPayment(
    request: $request
);

if ($response->propertyPayment !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `$request`                                                                                       | [Operations\PatchPropertyPaymentRequest](../../Models/Operations/PatchPropertyPaymentRequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |

### Response

**[?Operations\PatchPropertyPaymentResponse](../../Models/Operations/PatchPropertyPaymentResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchPropertyProspect

Updates the PropertyProspect identified by `id`. Provide the unified PropertyProspect fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchPropertyProspect" method="patch" path="/property/{connection_id}/prospect/{id}" example="property_prospect" -->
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

$request = new Operations\PatchPropertyProspectRequest(
    propertyProspect: new Shared\PropertyProspect(
        createdAt: Utils\Utils::parseDateTime('2020-10-31T22:28:29.008Z'),
        currency: 'USD',
        desiredMoveInAt: Utils\Utils::parseDateTime('2024-01-28T11:44:15.995Z'),
        emails: [
            new Shared\PropertyEmail(
                email: 'kristian.howe@outlook.com',
                type: Shared\PropertyEmailType::Home,
            ),
        ],
        firstName: 'Kristian',
        id: 'b89eb28f-7a13-4076-862b-b7d27922f04d',
        lastName: 'Howe',
        maxRentAmount: 1113,
        metadata: [],
        name: 'Kristian Howe',
        source: 'Walk-in',
        status: Shared\PropertyProspectStatus::Leased,
        telephones: [
            new Shared\PropertyTelephone(
                telephone: '+12616412510',
                type: Shared\PropertyTelephoneType::Mobile,
            ),
        ],
        updatedAt: Utils\Utils::parseDateTime('2026-11-17T17:42:15.297Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->patchPropertyProspect(
    request: $request
);

if ($response->propertyProspect !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `$request`                                                                                         | [Operations\PatchPropertyProspectRequest](../../Models/Operations/PatchPropertyProspectRequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |

### Response

**[?Operations\PatchPropertyProspectResponse](../../Models/Operations/PatchPropertyProspectResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchPropertyReservation

Updates the PropertyReservation identified by `id`. Provide the unified PropertyReservation fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchPropertyReservation" method="patch" path="/property/{connection_id}/reservation/{id}" example="property_reservation" -->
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

$request = new Operations\PatchPropertyReservationRequest(
    propertyReservation: new Shared\PropertyReservation(
        adults: 4,
        balanceAmount: 2181.6,
        children: 2,
        confirmationCode: 'TDDQ88ZYCY',
        createdAt: Utils\Utils::parseDateTime('2022-06-03T01:40:03.655Z'),
        currency: 'USD',
        endAt: Utils\Utils::parseDateTime('2022-10-06T17:17:08.838Z'),
        estimatedDepartureTime: '10:00',
        guestEmail: 'mariam.metz@hotmail.com',
        guestName: 'Mariam Metz',
        guests: 6,
        id: 'b65818a0-47c9-4e5b-b39f-3d8a6186fc90',
        lineItems: [
            new Shared\PropertyLineitem(
                amount: 1980,
                description: '11 nights',
                isMandatory: true,
                name: 'Accommodation',
                type: Shared\PropertyLineitemType::Base,
            ),
            new Shared\PropertyLineitem(
                amount: 162,
                isMandatory: true,
                name: 'Cleaning fee',
                type: Shared\PropertyLineitemType::Fee,
            ),
            new Shared\PropertyLineitem(
                amount: 237.6,
                isMandatory: true,
                name: 'Lodging tax',
                type: Shared\PropertyLineitemType::Tax,
            ),
            new Shared\PropertyLineitem(
                amount: -198,
                isMandatory: false,
                name: 'Weekly discount',
                type: Shared\PropertyLineitemType::Discount,
            ),
        ],
        metadata: [],
        nights: 11,
        notes: 'Volva quas trepide vae earum temptatio tertius dedico adfectus veniam.',
        paidAmount: 0,
        pets: 1,
        source: 'Vrbo',
        startAt: Utils\Utils::parseDateTime('2022-09-25T17:17:08.838Z'),
        status: Shared\PropertyReservationStatus::Pending,
        totalAmount: 2181.6,
        updatedAt: Utils\Utils::parseDateTime('2022-11-22T00:37:42.003Z'),
        webUrl: 'https://winged-lox.name/',
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->patchPropertyReservation(
    request: $request
);

if ($response->propertyReservation !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                               | [Operations\PatchPropertyReservationRequest](../../Models/Operations/PatchPropertyReservationRequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |

### Response

**[?Operations\PatchPropertyReservationResponse](../../Models/Operations/PatchPropertyReservationResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchPropertyResident

Updates the PropertyResident identified by `id`. Provide the unified PropertyResident fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchPropertyResident" method="patch" path="/property/{connection_id}/resident/{id}" example="property_resident" -->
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

$request = new Operations\PatchPropertyResidentRequest(
    propertyResident: new Shared\PropertyResident(
        balanceAmount: 1150,
        createdAt: Utils\Utils::parseDateTime('2020-07-09T03:49:17.269Z'),
        currency: 'USD',
        emails: [
            new Shared\PropertyEmail(
                email: 'sallie.daniel@hotmail.com',
                type: Shared\PropertyEmailType::Home,
            ),
        ],
        firstName: 'Sallie',
        id: 'a5d19967-0be8-45c4-ace2-7fb496722508',
        lastName: 'Daniel',
        metadata: [],
        moveInAt: Utils\Utils::parseDateTime('2022-12-15T17:17:10.101Z'),
        name: 'Sallie Daniel',
        notes: 'Ait canto arguo optio ventus adiuvo odio abeo.',
        status: Shared\PropertyResidentStatus::Other,
        telephones: [
            new Shared\PropertyTelephone(
                telephone: '+13365370073',
                type: Shared\PropertyTelephoneType::Mobile,
            ),
        ],
        type: Shared\PropertyResidentType::CoResident,
        updatedAt: Utils\Utils::parseDateTime('2022-01-01T16:10:37.599Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->patchPropertyResident(
    request: $request
);

if ($response->propertyResident !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `$request`                                                                                         | [Operations\PatchPropertyResidentRequest](../../Models/Operations/PatchPropertyResidentRequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |

### Response

**[?Operations\PatchPropertyResidentResponse](../../Models/Operations/PatchPropertyResidentResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchPropertyReview

Updates the PropertyReview identified by `id`. Provide the unified PropertyReview fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchPropertyReview" method="patch" path="/property/{connection_id}/review/{id}" example="property_review" -->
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

$request = new Operations\PatchPropertyReviewRequest(
    propertyReview: new Shared\PropertyReview(
        authorName: 'Hilma Volkman',
        categoryRatings: [
            new Shared\PropertyCategoryrating(
                category: Shared\PropertyCategoryratingCategory::Cleanliness,
                comment: 'Sum blanditiis terreo adinventitias capitulus dolorem verus studio voluptates temperantia.',
                rating: 5,
            ),
            new Shared\PropertyCategoryrating(
                category: Shared\PropertyCategoryratingCategory::Accuracy,
                comment: 'Avarus caelum curvo utor odit arcesso quisquam.',
                rating: 4,
            ),
            new Shared\PropertyCategoryrating(
                category: Shared\PropertyCategoryratingCategory::Communication,
                rating: 1,
            ),
            new Shared\PropertyCategoryrating(
                category: Shared\PropertyCategoryratingCategory::Checkin,
                rating: 1,
            ),
            new Shared\PropertyCategoryrating(
                category: Shared\PropertyCategoryratingCategory::Location,
                rating: 2,
            ),
            new Shared\PropertyCategoryrating(
                category: Shared\PropertyCategoryratingCategory::Value,
                comment: 'Iusto artificiose odit nemo sui.',
                rating: 5,
            ),
        ],
        content: 'Attonbitus comitatus auditor. Tergo nostrum deleo vomica comprehendo tertius summopere. Apparatus incidunt tabula pauci confido colo fugiat umquam perferendis amitto.',
        createdAt: Utils\Utils::parseDateTime('2022-10-17T11:17:07.682Z'),
        id: '17ef717c-0901-4389-af99-b36e969bb4b4',
        isPublic: true,
        metadata: [],
        privateFeedback: 'Patria stella magni.',
        rating: 3,
        source: 'Airbnb',
        updatedAt: Utils\Utils::parseDateTime('2026-04-04T01:43:28.756Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->patchPropertyReview(
    request: $request
);

if ($response->propertyReview !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\PatchPropertyReviewRequest](../../Models/Operations/PatchPropertyReviewRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\PatchPropertyReviewResponse](../../Models/Operations/PatchPropertyReviewResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchPropertyUnit

Updates the PropertyUnit identified by `id`. Provide the unified PropertyUnit fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchPropertyUnit" method="patch" path="/property/{connection_id}/unit/{id}" example="property_unit" -->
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

$request = new Operations\PatchPropertyUnitRequest(
    propertyUnit: new Shared\PropertyUnit(
        amenities: [
            'Dishwasher',
            'In-unit laundry',
            'Balcony',
        ],
        bathrooms: 3,
        bedrooms: 2,
        createdAt: Utils\Utils::parseDateTime('2022-05-30T23:01:41.452Z'),
        currency: 'USD',
        description: 'Conqueror optio vix fuga voveo.',
        floor: '2',
        id: '47e7e48f-b8a6-41a5-b631-5220caae5241',
        imageUrls: [],
        isAvailable: false,
        marketRentAmount: 3829,
        metadata: [],
        name: '1946',
        squareFeet: 598,
        status: Shared\PropertyUnitStatus::Unavailable,
        updatedAt: Utils\Utils::parseDateTime('2026-04-27T00:11:17.720Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->patchPropertyUnit(
    request: $request
);

if ($response->propertyUnit !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `$request`                                                                                 | [Operations\PatchPropertyUnitRequest](../../Models/Operations/PatchPropertyUnitRequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |

### Response

**[?Operations\PatchPropertyUnitResponse](../../Models/Operations/PatchPropertyUnitResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## patchPropertyWorkorder

Updates the PropertyWorkorder identified by `id`. Provide the unified PropertyWorkorder fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="patchPropertyWorkorder" method="patch" path="/property/{connection_id}/workorder/{id}" example="property_workorder" -->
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

$request = new Operations\PatchPropertyWorkorderRequest(
    propertyWorkorder: new Shared\PropertyWorkorder(
        category: 'General',
        completedAt: Utils\Utils::parseDateTime('2021-12-16T07:43:06.947Z'),
        costAmount: 1363,
        createdAt: Utils\Utils::parseDateTime('2020-02-29T13:01:14.602Z'),
        currency: 'USD',
        description: 'Substantia confido accommodo verumtamen valetudo numquam.',
        dueAt: Utils\Utils::parseDateTime('2024-01-05T21:50:39.334Z'),
        id: '4a7bdc10-4123-4786-b043-fe208f4a500b',
        isEntryPermitted: false,
        metadata: [],
        name: 'Broken dishwasher',
        priority: Shared\Priority::High,
        scheduledAt: Utils\Utils::parseDateTime('2024-01-02T03:43:37.840Z'),
        status: Shared\PropertyWorkorderStatus::Completed,
        updatedAt: Utils\Utils::parseDateTime('2020-11-29T07:58:28.248Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->patchPropertyWorkorder(
    request: $request
);

if ($response->propertyWorkorder !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\PatchPropertyWorkorderRequest](../../Models/Operations/PatchPropertyWorkorderRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\PatchPropertyWorkorderResponse](../../Models/Operations/PatchPropertyWorkorderResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## removeAnalyticsProperty

Deletes the AnalyticsProperty identified by `id`.

### Example Usage

<!-- UsageSnippet language="php" operationID="removeAnalyticsProperty" method="delete" path="/analytics/{connection_id}/property/{id}" -->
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

$request = new Operations\RemoveAnalyticsPropertyRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->removeAnalyticsProperty(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `$request`                                                                                             | [Operations\RemoveAnalyticsPropertyRequest](../../Models/Operations/RemoveAnalyticsPropertyRequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |

### Response

**[?Operations\RemoveAnalyticsPropertyResponse](../../Models/Operations/RemoveAnalyticsPropertyResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## removePropertyBuilding

Deletes the PropertyBuilding identified by `id`.

### Example Usage

<!-- UsageSnippet language="php" operationID="removePropertyBuilding" method="delete" path="/property/{connection_id}/building/{id}" -->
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

$request = new Operations\RemovePropertyBuildingRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->removePropertyBuilding(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\RemovePropertyBuildingRequest](../../Models/Operations/RemovePropertyBuildingRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\RemovePropertyBuildingResponse](../../Models/Operations/RemovePropertyBuildingResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## removePropertyCharge

Deletes the PropertyCharge identified by `id`.

### Example Usage

<!-- UsageSnippet language="php" operationID="removePropertyCharge" method="delete" path="/property/{connection_id}/charge/{id}" -->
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

$request = new Operations\RemovePropertyChargeRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->removePropertyCharge(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `$request`                                                                                       | [Operations\RemovePropertyChargeRequest](../../Models/Operations/RemovePropertyChargeRequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |

### Response

**[?Operations\RemovePropertyChargeResponse](../../Models/Operations/RemovePropertyChargeResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## removePropertyGuest

Deletes the PropertyGuest identified by `id`.

### Example Usage

<!-- UsageSnippet language="php" operationID="removePropertyGuest" method="delete" path="/property/{connection_id}/guest/{id}" -->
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

$request = new Operations\RemovePropertyGuestRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->removePropertyGuest(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\RemovePropertyGuestRequest](../../Models/Operations/RemovePropertyGuestRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\RemovePropertyGuestResponse](../../Models/Operations/RemovePropertyGuestResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## removePropertyLease

Deletes the PropertyLease identified by `id`.

### Example Usage

<!-- UsageSnippet language="php" operationID="removePropertyLease" method="delete" path="/property/{connection_id}/lease/{id}" -->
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

$request = new Operations\RemovePropertyLeaseRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->removePropertyLease(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\RemovePropertyLeaseRequest](../../Models/Operations/RemovePropertyLeaseRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\RemovePropertyLeaseResponse](../../Models/Operations/RemovePropertyLeaseResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## removePropertyListing

Deletes the PropertyListing identified by `id`.

### Example Usage

<!-- UsageSnippet language="php" operationID="removePropertyListing" method="delete" path="/property/{connection_id}/listing/{id}" -->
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

$request = new Operations\RemovePropertyListingRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->removePropertyListing(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `$request`                                                                                         | [Operations\RemovePropertyListingRequest](../../Models/Operations/RemovePropertyListingRequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |

### Response

**[?Operations\RemovePropertyListingResponse](../../Models/Operations/RemovePropertyListingResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## removePropertyPayment

Deletes the PropertyPayment identified by `id`.

### Example Usage

<!-- UsageSnippet language="php" operationID="removePropertyPayment" method="delete" path="/property/{connection_id}/payment/{id}" -->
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

$request = new Operations\RemovePropertyPaymentRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->removePropertyPayment(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `$request`                                                                                         | [Operations\RemovePropertyPaymentRequest](../../Models/Operations/RemovePropertyPaymentRequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |

### Response

**[?Operations\RemovePropertyPaymentResponse](../../Models/Operations/RemovePropertyPaymentResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## removePropertyProspect

Deletes the PropertyProspect identified by `id`.

### Example Usage

<!-- UsageSnippet language="php" operationID="removePropertyProspect" method="delete" path="/property/{connection_id}/prospect/{id}" -->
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

$request = new Operations\RemovePropertyProspectRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->removePropertyProspect(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\RemovePropertyProspectRequest](../../Models/Operations/RemovePropertyProspectRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\RemovePropertyProspectResponse](../../Models/Operations/RemovePropertyProspectResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## removePropertyReservation

Deletes the PropertyReservation identified by `id`.

### Example Usage

<!-- UsageSnippet language="php" operationID="removePropertyReservation" method="delete" path="/property/{connection_id}/reservation/{id}" -->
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

$request = new Operations\RemovePropertyReservationRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->removePropertyReservation(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                                 | [Operations\RemovePropertyReservationRequest](../../Models/Operations/RemovePropertyReservationRequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |

### Response

**[?Operations\RemovePropertyReservationResponse](../../Models/Operations/RemovePropertyReservationResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## removePropertyResident

Deletes the PropertyResident identified by `id`.

### Example Usage

<!-- UsageSnippet language="php" operationID="removePropertyResident" method="delete" path="/property/{connection_id}/resident/{id}" -->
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

$request = new Operations\RemovePropertyResidentRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->removePropertyResident(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\RemovePropertyResidentRequest](../../Models/Operations/RemovePropertyResidentRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\RemovePropertyResidentResponse](../../Models/Operations/RemovePropertyResidentResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## removePropertyUnit

Deletes the PropertyUnit identified by `id`.

### Example Usage

<!-- UsageSnippet language="php" operationID="removePropertyUnit" method="delete" path="/property/{connection_id}/unit/{id}" -->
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

$request = new Operations\RemovePropertyUnitRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->removePropertyUnit(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `$request`                                                                                   | [Operations\RemovePropertyUnitRequest](../../Models/Operations/RemovePropertyUnitRequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |

### Response

**[?Operations\RemovePropertyUnitResponse](../../Models/Operations/RemovePropertyUnitResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## removePropertyWorkorder

Deletes the PropertyWorkorder identified by `id`.

### Example Usage

<!-- UsageSnippet language="php" operationID="removePropertyWorkorder" method="delete" path="/property/{connection_id}/workorder/{id}" -->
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

$request = new Operations\RemovePropertyWorkorderRequest(
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->removePropertyWorkorder(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `$request`                                                                                             | [Operations\RemovePropertyWorkorderRequest](../../Models/Operations/RemovePropertyWorkorderRequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |

### Response

**[?Operations\RemovePropertyWorkorderResponse](../../Models/Operations/RemovePropertyWorkorderResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updateAnalyticsProperty

Updates the AnalyticsProperty identified by `id`. Provide the unified AnalyticsProperty fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="updateAnalyticsProperty" method="put" path="/analytics/{connection_id}/property/{id}" example="analytics_property" -->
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

$request = new Operations\UpdateAnalyticsPropertyRequest(
    analyticsProperty: new Shared\AnalyticsProperty(
        createdAt: Utils\Utils::parseDateTime('2021-09-05T19:04:58.430Z'),
        currency: 'USD',
        id: '63746ddf-363d-4dee-8bb7-81b89a1fdd4d',
        name: 'Graham - Glover',
        timezone: 'UTC',
        updatedAt: Utils\Utils::parseDateTime('2021-09-15T03:45:17.090Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->updateAnalyticsProperty(
    request: $request
);

if ($response->analyticsProperty !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `$request`                                                                                             | [Operations\UpdateAnalyticsPropertyRequest](../../Models/Operations/UpdateAnalyticsPropertyRequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |

### Response

**[?Operations\UpdateAnalyticsPropertyResponse](../../Models/Operations/UpdateAnalyticsPropertyResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updatePropertyBuilding

Updates the PropertyBuilding identified by `id`. Provide the unified PropertyBuilding fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="updatePropertyBuilding" method="put" path="/property/{connection_id}/building/{id}" example="property_building" -->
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

$request = new Operations\UpdatePropertyBuildingRequest(
    propertyBuilding: new Shared\PropertyBuilding(
        address: new Shared\PropertyPropertyBuildingAddress(
            address1: '29067 West Street',
            city: 'West Noemy',
            country: 'United States',
            countryCode: 'US',
            postalCode: '72912-3359',
            region: 'Arkansas',
            regionCode: 'NJ',
        ),
        createdAt: Utils\Utils::parseDateTime('2023-05-07T18:53:59.761Z'),
        description: 'Auctus asporto deserunt uredo vae adsidue mollitia laboriosam temeritas cerno. Venustas maiores consectetur. Cito somnus provident.',
        emails: [
            new Shared\PropertyEmail(
                email: 'Nathan_Walter@gmail.com',
                type: Shared\PropertyEmailType::Work,
            ),
        ],
        id: 'ebc9415d-8a14-48c6-9e05-2d8634375982',
        imageUrls: [
            'https://picsum.photos/seed/iKwTH/3933/54',
        ],
        isActive: false,
        latitude: -57.9167,
        longitude: 167.1389,
        metadata: [],
        name: 'Murphy Ways Lofts',
        telephones: [
            new Shared\PropertyTelephone(
                telephone: '+19309710348',
                type: Shared\PropertyTelephoneType::Work,
            ),
        ],
        timezone: 'America/Los_Angeles',
        type: Shared\PropertyBuildingType::Student,
        unitCount: 132,
        updatedAt: Utils\Utils::parseDateTime('2026-10-07T15:52:04.963Z'),
        yearBuilt: 1963,
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->updatePropertyBuilding(
    request: $request
);

if ($response->propertyBuilding !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\UpdatePropertyBuildingRequest](../../Models/Operations/UpdatePropertyBuildingRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\UpdatePropertyBuildingResponse](../../Models/Operations/UpdatePropertyBuildingResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updatePropertyCharge

Updates the PropertyCharge identified by `id`. Provide the unified PropertyCharge fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="updatePropertyCharge" method="put" path="/property/{connection_id}/charge/{id}" example="property_charge" -->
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

$request = new Operations\UpdatePropertyChargeRequest(
    propertyCharge: new Shared\PropertyCharge(
        balanceAmount: 2174,
        createdAt: Utils\Utils::parseDateTime('2020-02-13T15:06:35.052Z'),
        currency: 'USD',
        dueAt: Utils\Utils::parseDateTime('2023-06-13T08:54:02.758Z'),
        id: '4bf4d04d-3ee8-41b7-92ca-08246e633a4f',
        isRecurring: true,
        metadata: [],
        name: 'Rent',
        postedAt: Utils\Utils::parseDateTime('2023-06-13T08:54:02.758Z'),
        totalAmount: 2174,
        type: Shared\PropertyChargeType::Rent,
        updatedAt: Utils\Utils::parseDateTime('2021-08-08T22:32:18.279Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->updatePropertyCharge(
    request: $request
);

if ($response->propertyCharge !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `$request`                                                                                       | [Operations\UpdatePropertyChargeRequest](../../Models/Operations/UpdatePropertyChargeRequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |

### Response

**[?Operations\UpdatePropertyChargeResponse](../../Models/Operations/UpdatePropertyChargeResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updatePropertyGuest

Updates the PropertyGuest identified by `id`. Provide the unified PropertyGuest fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="updatePropertyGuest" method="put" path="/property/{connection_id}/guest/{id}" example="property_guest" -->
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

$request = new Operations\UpdatePropertyGuestRequest(
    propertyGuest: new Shared\PropertyGuest(
        address: new Shared\PropertyPropertyGuestAddress(
            address1: '5781 Jules Rest',
            city: 'Brandiborough',
            country: 'Uruguay',
            countryCode: 'IS',
            postalCode: '29167',
            region: 'Mississippi',
        ),
        companyName: 'Hettinger - Lockman',
        createdAt: Utils\Utils::parseDateTime('2021-10-17T05:59:05.070Z'),
        emails: [
            new Shared\PropertyEmail(
                email: 'ed.pacocha@icloud.com',
                type: Shared\PropertyEmailType::Home,
            ),
        ],
        firstName: 'Ed',
        id: '4a6bf3bf-9934-4e18-8411-0e9b08b86a19',
        imageUrl: 'https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/48.jpg',
        language: 'es',
        lastName: 'Pacocha',
        metadata: [],
        name: 'Ed Pacocha',
        nationality: 'AW',
        notes: 'Officia cinis corrumpo conspergo delibero contra bos repellat.',
        telephones: [
            new Shared\PropertyTelephone(
                telephone: '+14843285877',
                type: Shared\PropertyTelephoneType::Mobile,
            ),
        ],
        updatedAt: Utils\Utils::parseDateTime('2025-08-12T08:07:32.628Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->updatePropertyGuest(
    request: $request
);

if ($response->propertyGuest !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\UpdatePropertyGuestRequest](../../Models/Operations/UpdatePropertyGuestRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\UpdatePropertyGuestResponse](../../Models/Operations/UpdatePropertyGuestResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updatePropertyLease

Updates the PropertyLease identified by `id`. Provide the unified PropertyLease fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="updatePropertyLease" method="put" path="/property/{connection_id}/lease/{id}" example="property_lease" -->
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

$request = new Operations\UpdatePropertyLeaseRequest(
    propertyLease: new Shared\PropertyLease(
        balanceAmount: 0,
        createdAt: Utils\Utils::parseDateTime('2023-06-18T17:26:45.443Z'),
        currency: 'USD',
        endAt: Utils\Utils::parseDateTime('2023-10-11T17:49:50.467Z'),
        id: '24dbd596-28a0-4ed2-ad3a-35b98063a844',
        isMonthToMonth: true,
        metadata: [],
        moveInAt: Utils\Utils::parseDateTime('2022-10-11T17:49:50.467Z'),
        notes: 'Ascisco aliquam vulariter brevis amissio.',
        rentAmount: 974,
        startAt: Utils\Utils::parseDateTime('2022-10-11T17:49:50.467Z'),
        status: Shared\PropertyLeaseStatus::Active,
        updatedAt: Utils\Utils::parseDateTime('2024-01-27T08:17:44.105Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->updatePropertyLease(
    request: $request
);

if ($response->propertyLease !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\UpdatePropertyLeaseRequest](../../Models/Operations/UpdatePropertyLeaseRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\UpdatePropertyLeaseResponse](../../Models/Operations/UpdatePropertyLeaseResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updatePropertyListing

Updates the PropertyListing identified by `id`. Provide the unified PropertyListing fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="updatePropertyListing" method="put" path="/property/{connection_id}/listing/{id}" example="property_listing" -->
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

$request = new Operations\UpdatePropertyListingRequest(
    propertyListing: new Shared\PropertyListing(
        address: new Shared\PropertyPropertyListingAddress(
            address1: '7424 1st Avenue',
            city: 'Porterville',
            country: 'United States',
            countryCode: 'US',
            postalCode: '95594-3059',
            region: 'Louisiana',
            regionCode: 'ID',
        ),
        amenities: [
            'Wifi',
            'Kitchen',
            'Free parking',
        ],
        bathrooms: 1,
        bedrooms: 4,
        beds: 8,
        channels: [
            new Shared\PropertyChannel(
                name: 'Booking.com',
                webUrl: 'https://gentle-flat.name',
            ),
        ],
        checkInEndTime: '22:00',
        checkInStartTime: '15:00',
        checkOutTime: '11:00',
        cleaningFeeAmount: 134,
        createdAt: Utils\Utils::parseDateTime('2021-01-08T09:27:35.485Z'),
        currency: 'USD',
        description: 'Cruentus demoror censura caveo sponte statim. Cursim angulus arbitro barba summopere subnecto curto vulticulus comparo surgo. Carmen deputo defluo abscido conatus arbustum sequi abbas complectus demum.',
        houseRules: 'No smoking. No parties or events.',
        id: 'd44b3229-8688-4f63-bc24-9e620ac13e13',
        imageUrls: [
            'https://picsum.photos/seed/cCdY57x3Vw/2822/2061',
            'https://picsum.photos/seed/nH6zsBCr/1004/2259',
        ],
        latitude: -73.4369,
        longitude: 97.314,
        maxNights: 15,
        maxOccupancy: 5,
        metadata: [],
        minNights: 1,
        name: 'ironclad Loft',
        rating: 4.9,
        reviewCount: 343,
        startPriceAmount: 470,
        timezone: 'America/Los_Angeles',
        type: Shared\PropertyListingType::Room,
        updatedAt: Utils\Utils::parseDateTime('2026-10-29T11:57:00.092Z'),
        webUrl: 'https://oval-junior.info',
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->updatePropertyListing(
    request: $request
);

if ($response->propertyListing !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `$request`                                                                                         | [Operations\UpdatePropertyListingRequest](../../Models/Operations/UpdatePropertyListingRequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |

### Response

**[?Operations\UpdatePropertyListingResponse](../../Models/Operations/UpdatePropertyListingResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updatePropertyPayment

Updates the PropertyPayment identified by `id`. Provide the unified PropertyPayment fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="updatePropertyPayment" method="put" path="/property/{connection_id}/payment/{id}" example="property_payment" -->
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

$request = new Operations\UpdatePropertyPaymentRequest(
    propertyPayment: new Shared\PropertyPayment(
        createdAt: Utils\Utils::parseDateTime('2021-04-12T17:20:54.352Z'),
        currency: 'USD',
        id: '85a4b36f-0b16-4e94-aaa5-8d1f4585c8c3',
        metadata: [],
        method: Shared\Method::DebitCard,
        notes: 'Velum sequi sumptus acquiro totus cruciamentum conscendo dolor cruciamentum.',
        paidAt: Utils\Utils::parseDateTime('2023-12-18T07:11:07.579Z'),
        status: Shared\PropertyPaymentStatus::Other,
        totalAmount: 4484,
        updatedAt: Utils\Utils::parseDateTime('2021-12-24T02:16:15.970Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->updatePropertyPayment(
    request: $request
);

if ($response->propertyPayment !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `$request`                                                                                         | [Operations\UpdatePropertyPaymentRequest](../../Models/Operations/UpdatePropertyPaymentRequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |

### Response

**[?Operations\UpdatePropertyPaymentResponse](../../Models/Operations/UpdatePropertyPaymentResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updatePropertyProspect

Updates the PropertyProspect identified by `id`. Provide the unified PropertyProspect fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="updatePropertyProspect" method="put" path="/property/{connection_id}/prospect/{id}" example="property_prospect" -->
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

$request = new Operations\UpdatePropertyProspectRequest(
    propertyProspect: new Shared\PropertyProspect(
        createdAt: Utils\Utils::parseDateTime('2020-10-31T22:28:29.008Z'),
        currency: 'USD',
        desiredMoveInAt: Utils\Utils::parseDateTime('2024-01-28T11:44:15.995Z'),
        emails: [
            new Shared\PropertyEmail(
                email: 'kristian.howe@outlook.com',
                type: Shared\PropertyEmailType::Home,
            ),
        ],
        firstName: 'Kristian',
        id: 'b89eb28f-7a13-4076-862b-b7d27922f04d',
        lastName: 'Howe',
        maxRentAmount: 1113,
        metadata: [],
        name: 'Kristian Howe',
        source: 'Walk-in',
        status: Shared\PropertyProspectStatus::Leased,
        telephones: [
            new Shared\PropertyTelephone(
                telephone: '+12616412510',
                type: Shared\PropertyTelephoneType::Mobile,
            ),
        ],
        updatedAt: Utils\Utils::parseDateTime('2026-11-17T17:42:15.297Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->updatePropertyProspect(
    request: $request
);

if ($response->propertyProspect !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\UpdatePropertyProspectRequest](../../Models/Operations/UpdatePropertyProspectRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\UpdatePropertyProspectResponse](../../Models/Operations/UpdatePropertyProspectResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updatePropertyReservation

Updates the PropertyReservation identified by `id`. Provide the unified PropertyReservation fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="updatePropertyReservation" method="put" path="/property/{connection_id}/reservation/{id}" example="property_reservation" -->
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

$request = new Operations\UpdatePropertyReservationRequest(
    propertyReservation: new Shared\PropertyReservation(
        adults: 4,
        balanceAmount: 2181.6,
        children: 2,
        confirmationCode: 'TDDQ88ZYCY',
        createdAt: Utils\Utils::parseDateTime('2022-06-03T01:40:03.655Z'),
        currency: 'USD',
        endAt: Utils\Utils::parseDateTime('2022-10-06T17:17:08.838Z'),
        estimatedDepartureTime: '10:00',
        guestEmail: 'mariam.metz@hotmail.com',
        guestName: 'Mariam Metz',
        guests: 6,
        id: 'b65818a0-47c9-4e5b-b39f-3d8a6186fc90',
        lineItems: [
            new Shared\PropertyLineitem(
                amount: 1980,
                description: '11 nights',
                isMandatory: true,
                name: 'Accommodation',
                type: Shared\PropertyLineitemType::Base,
            ),
            new Shared\PropertyLineitem(
                amount: 162,
                isMandatory: true,
                name: 'Cleaning fee',
                type: Shared\PropertyLineitemType::Fee,
            ),
            new Shared\PropertyLineitem(
                amount: 237.6,
                isMandatory: true,
                name: 'Lodging tax',
                type: Shared\PropertyLineitemType::Tax,
            ),
            new Shared\PropertyLineitem(
                amount: -198,
                isMandatory: false,
                name: 'Weekly discount',
                type: Shared\PropertyLineitemType::Discount,
            ),
        ],
        metadata: [],
        nights: 11,
        notes: 'Volva quas trepide vae earum temptatio tertius dedico adfectus veniam.',
        paidAmount: 0,
        pets: 1,
        source: 'Vrbo',
        startAt: Utils\Utils::parseDateTime('2022-09-25T17:17:08.838Z'),
        status: Shared\PropertyReservationStatus::Pending,
        totalAmount: 2181.6,
        updatedAt: Utils\Utils::parseDateTime('2022-11-22T00:37:42.003Z'),
        webUrl: 'https://winged-lox.name/',
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->updatePropertyReservation(
    request: $request
);

if ($response->propertyReservation !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                                 | [Operations\UpdatePropertyReservationRequest](../../Models/Operations/UpdatePropertyReservationRequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |

### Response

**[?Operations\UpdatePropertyReservationResponse](../../Models/Operations/UpdatePropertyReservationResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updatePropertyResident

Updates the PropertyResident identified by `id`. Provide the unified PropertyResident fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="updatePropertyResident" method="put" path="/property/{connection_id}/resident/{id}" example="property_resident" -->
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

$request = new Operations\UpdatePropertyResidentRequest(
    propertyResident: new Shared\PropertyResident(
        balanceAmount: 1150,
        createdAt: Utils\Utils::parseDateTime('2020-07-09T03:49:17.269Z'),
        currency: 'USD',
        emails: [
            new Shared\PropertyEmail(
                email: 'sallie.daniel@hotmail.com',
                type: Shared\PropertyEmailType::Home,
            ),
        ],
        firstName: 'Sallie',
        id: 'a5d19967-0be8-45c4-ace2-7fb496722508',
        lastName: 'Daniel',
        metadata: [],
        moveInAt: Utils\Utils::parseDateTime('2022-12-15T17:17:10.101Z'),
        name: 'Sallie Daniel',
        notes: 'Ait canto arguo optio ventus adiuvo odio abeo.',
        status: Shared\PropertyResidentStatus::Other,
        telephones: [
            new Shared\PropertyTelephone(
                telephone: '+13365370073',
                type: Shared\PropertyTelephoneType::Mobile,
            ),
        ],
        type: Shared\PropertyResidentType::CoResident,
        updatedAt: Utils\Utils::parseDateTime('2022-01-01T16:10:37.599Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->updatePropertyResident(
    request: $request
);

if ($response->propertyResident !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\UpdatePropertyResidentRequest](../../Models/Operations/UpdatePropertyResidentRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\UpdatePropertyResidentResponse](../../Models/Operations/UpdatePropertyResidentResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updatePropertyReview

Updates the PropertyReview identified by `id`. Provide the unified PropertyReview fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="updatePropertyReview" method="put" path="/property/{connection_id}/review/{id}" example="property_review" -->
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

$request = new Operations\UpdatePropertyReviewRequest(
    propertyReview: new Shared\PropertyReview(
        authorName: 'Hilma Volkman',
        categoryRatings: [
            new Shared\PropertyCategoryrating(
                category: Shared\PropertyCategoryratingCategory::Cleanliness,
                comment: 'Sum blanditiis terreo adinventitias capitulus dolorem verus studio voluptates temperantia.',
                rating: 5,
            ),
            new Shared\PropertyCategoryrating(
                category: Shared\PropertyCategoryratingCategory::Accuracy,
                comment: 'Avarus caelum curvo utor odit arcesso quisquam.',
                rating: 4,
            ),
            new Shared\PropertyCategoryrating(
                category: Shared\PropertyCategoryratingCategory::Communication,
                rating: 1,
            ),
            new Shared\PropertyCategoryrating(
                category: Shared\PropertyCategoryratingCategory::Checkin,
                rating: 1,
            ),
            new Shared\PropertyCategoryrating(
                category: Shared\PropertyCategoryratingCategory::Location,
                rating: 2,
            ),
            new Shared\PropertyCategoryrating(
                category: Shared\PropertyCategoryratingCategory::Value,
                comment: 'Iusto artificiose odit nemo sui.',
                rating: 5,
            ),
        ],
        content: 'Attonbitus comitatus auditor. Tergo nostrum deleo vomica comprehendo tertius summopere. Apparatus incidunt tabula pauci confido colo fugiat umquam perferendis amitto.',
        createdAt: Utils\Utils::parseDateTime('2022-10-17T11:17:07.682Z'),
        id: '17ef717c-0901-4389-af99-b36e969bb4b4',
        isPublic: true,
        metadata: [],
        privateFeedback: 'Patria stella magni.',
        rating: 3,
        source: 'Airbnb',
        updatedAt: Utils\Utils::parseDateTime('2026-04-04T01:43:28.756Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->updatePropertyReview(
    request: $request
);

if ($response->propertyReview !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `$request`                                                                                       | [Operations\UpdatePropertyReviewRequest](../../Models/Operations/UpdatePropertyReviewRequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |

### Response

**[?Operations\UpdatePropertyReviewResponse](../../Models/Operations/UpdatePropertyReviewResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updatePropertyUnit

Updates the PropertyUnit identified by `id`. Provide the unified PropertyUnit fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="updatePropertyUnit" method="put" path="/property/{connection_id}/unit/{id}" example="property_unit" -->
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

$request = new Operations\UpdatePropertyUnitRequest(
    propertyUnit: new Shared\PropertyUnit(
        amenities: [
            'Dishwasher',
            'In-unit laundry',
            'Balcony',
        ],
        bathrooms: 3,
        bedrooms: 2,
        createdAt: Utils\Utils::parseDateTime('2022-05-30T23:01:41.452Z'),
        currency: 'USD',
        description: 'Conqueror optio vix fuga voveo.',
        floor: '2',
        id: '47e7e48f-b8a6-41a5-b631-5220caae5241',
        imageUrls: [],
        isAvailable: false,
        marketRentAmount: 3829,
        metadata: [],
        name: '1946',
        squareFeet: 598,
        status: Shared\PropertyUnitStatus::Unavailable,
        updatedAt: Utils\Utils::parseDateTime('2026-04-27T00:11:17.720Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->updatePropertyUnit(
    request: $request
);

if ($response->propertyUnit !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `$request`                                                                                   | [Operations\UpdatePropertyUnitRequest](../../Models/Operations/UpdatePropertyUnitRequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |

### Response

**[?Operations\UpdatePropertyUnitResponse](../../Models/Operations/UpdatePropertyUnitResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |

## updatePropertyWorkorder

Updates the PropertyWorkorder identified by `id`. Provide the unified PropertyWorkorder fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="php" operationID="updatePropertyWorkorder" method="put" path="/property/{connection_id}/workorder/{id}" example="property_workorder" -->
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

$request = new Operations\UpdatePropertyWorkorderRequest(
    propertyWorkorder: new Shared\PropertyWorkorder(
        category: 'General',
        completedAt: Utils\Utils::parseDateTime('2021-12-16T07:43:06.947Z'),
        costAmount: 1363,
        createdAt: Utils\Utils::parseDateTime('2020-02-29T13:01:14.602Z'),
        currency: 'USD',
        description: 'Substantia confido accommodo verumtamen valetudo numquam.',
        dueAt: Utils\Utils::parseDateTime('2024-01-05T21:50:39.334Z'),
        id: '4a7bdc10-4123-4786-b043-fe208f4a500b',
        isEntryPermitted: false,
        metadata: [],
        name: 'Broken dishwasher',
        priority: Shared\Priority::High,
        scheduledAt: Utils\Utils::parseDateTime('2024-01-02T03:43:37.840Z'),
        status: Shared\PropertyWorkorderStatus::Completed,
        updatedAt: Utils\Utils::parseDateTime('2020-11-29T07:58:28.248Z'),
    ),
    connectionId: '<id>',
    id: '<id>',
);

$response = $sdk->property->updatePropertyWorkorder(
    request: $request
);

if ($response->propertyWorkorder !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `$request`                                                                                             | [Operations\UpdatePropertyWorkorderRequest](../../Models/Operations/UpdatePropertyWorkorderRequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |

### Response

**[?Operations\UpdatePropertyWorkorderResponse](../../Models/Operations/UpdatePropertyWorkorderResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |