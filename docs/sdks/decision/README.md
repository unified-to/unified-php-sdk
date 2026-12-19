# Decision

## Overview

### Available Operations

* [createGenaiDecision](#creategenaidecision) - Create a decision

## createGenaiDecision

Creates a GenaiDecision. Provide the unified GenaiDecision fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created GenaiDecision.

### Example Usage

<!-- UsageSnippet language="php" operationID="createGenaiDecision" method="post" path="/genai/{connection_id}/decision" example="genai_decision" -->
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

$request = new Operations\CreateGenaiDecisionRequest(
    genaiDecision: new Shared\GenaiDecision(
        answers: [
            new Shared\GenaiAnswer(
                confidence: 0.7631093072704971,
                id: 'o0ysSc4S',
                probabilities: [
                    new Shared\GenaiAnswerProbability(
                        option: 'qui',
                        probability: 0.1041784395929426,
                    ),
                    new Shared\GenaiAnswerProbability(
                        option: 'advenio',
                        probability: 0.020018219016492367,
                    ),
                ],
                score: 0.19052154896780849,
                type: Shared\GenaiAnswerType::Score,
                value: 'conor',
            ),
            new Shared\GenaiAnswer(
                confidence: 0.8946057627908885,
                id: 'clBft6dQ',
                probabilities: [
                    new Shared\GenaiAnswerProbability(
                        option: 'comitatus',
                        probability: 0.7115685022436082,
                    ),
                ],
                score: 0.9313188439700752,
                type: Shared\GenaiAnswerType::Choice,
                value: 'spoliatio',
            ),
        ],
        messages: [
            new Shared\GenaiContent(
                content: 'Aequitas voluptas carpo perferendis voluptates tamisium expedita urbanus.',
                images: [],
                role: Shared\Role::User,
            ),
            new Shared\GenaiContent(
                content: 'Summisse temptatio vicissitudo alius patria tot perspiciatis triduana agnitio.',
                images: [],
                role: Shared\Role::System,
            ),
        ],
        questions: [
            new Shared\GenaiQuestion(
                id: 'x3Rd3fyG',
                instructions: 'Suggero dedico sumo theatrum conitor tres aestivus defendo damnatio terminatio.',
                options: [
                    'vulgo',
                    'caterva',
                ],
                type: Shared\GenaiQuestionType::Boolean,
            ),
            new Shared\GenaiQuestion(
                id: 'MXDj653v',
                instructions: 'Voluptatem centum unde cervus defessus allatus amitto summisse.',
                options: [
                    'vita',
                    'sursum',
                ],
                type: Shared\GenaiQuestionType::Boolean,
            ),
        ],
        tokensUsed: 325,
    ),
    connectionId: '<id>',
);

$response = $sdk->decision->createGenaiDecision(
    request: $request
);

if ($response->genaiDecision !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `$request`                                                                                     | [Operations\CreateGenaiDecisionRequest](../../Models/Operations/CreateGenaiDecisionRequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |

### Response

**[?Operations\CreateGenaiDecisionResponse](../../Models/Operations/CreateGenaiDecisionResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\SDKException | 4XX, 5XX            | \*/\*               |