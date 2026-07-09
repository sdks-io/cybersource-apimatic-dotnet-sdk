# Network Tokens

```csharp
NetworkTokensController networkTokensController = client.NetworkTokensController;
```

## Class Name

`NetworkTokensController`

## Methods

* [Post Tokenized Card](../../doc/controllers/network-tokens.md#post-tokenized-card)
* [Get Tokenized Card](../../doc/controllers/network-tokens.md#get-tokenized-card)
* [Post Tokenized Card Delete](../../doc/controllers/network-tokens.md#post-tokenized-card-delete)
* [Post Token Payment Credentials V3](../../doc/controllers/network-tokens.md#post-token-payment-credentials-v3)
* [Post Token Payment Credentials](../../doc/controllers/network-tokens.md#post-token-payment-credentials)
* [Get Card Art Asset](../../doc/controllers/network-tokens.md#get-card-art-asset)
* [Post Issuer Life Cycle Simulation](../../doc/controllers/network-tokens.md#post-issuer-life-cycle-simulation)


# Post Tokenized Card

**Tokenized cards**<br>A Tokenized card represents a network token.
Network tokens perform better than regular card numbers and they are not necessarily invalidated when a cardholder loses their card, or it expires.
This API submits a request to the card association to create a network token. If successful, a tokenized card will be created in TMS to represent the network token.

```csharp
PostTokenizedCardAsync(
    Models.PostTokenizedCardRequest postTokenizedCardRequest,
    string profileId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `postTokenizedCardRequest` | [`PostTokenizedCardRequest`](../../doc/models/post-tokenized-card-request.md) | Body, Required | - |
| `profileId` | `string` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |

## Response Type

**200**: Returns an existing tokenized card associated with the supplied Id.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PostTokenizedCardResponse](../../doc/models/post-tokenized-card-response.md).

## Example Usage

```csharp
PostTokenizedCardRequest postTokenizedCardRequest = new PostTokenizedCardRequest
{
    Source = "source6",
};

try
{
    ApiResponse<PostTokenizedCardResponse> result = await networkTokensController.PostTokenizedCardAsync(postTokenizedCardRequest);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PostTokenizedCardException)
    {
       // TODO: Handle PostTokenizedCardException exception here
    }
    if (e is PostTokenizedCardException2Exception)
    {
       // TODO: Handle PostTokenizedCardException2Exception exception here
    }
    if (e is PostTokenizedCardException3Exception)
    {
       // TODO: Handle PostTokenizedCardException3Exception exception here
    }
    if (e is PostTokenizedCardException4Exception)
    {
       // TODO: Handle PostTokenizedCardException4Exception exception here
    }
    if (e is PostTokenizedCardException5Exception)
    {
       // TODO: Handle PostTokenizedCardException5Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | [`PostTokenizedCardException`](../../doc/models/post-tokenized-card-exception.md) |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`PostTokenizedCardException2Exception`](../../doc/models/post-tokenized-card-exception-2-exception.md) |
| 409 | Conflict. The token is linked to a Payment Instrument. | [`PostTokenizedCardException3Exception`](../../doc/models/post-tokenized-card-exception-3-exception.md) |
| 424 | Failed Dependency: e.g. The profile represented by the profile-id may not exist or the profile-id was entered incorrectly. | [`PostTokenizedCardException4Exception`](../../doc/models/post-tokenized-card-exception-4-exception.md) |
| 500 | Unexpected error. | [`PostTokenizedCardException5Exception`](../../doc/models/post-tokenized-card-exception-5-exception.md) |


# Get Tokenized Card

|**Tokenized Cards**<br>A Tokenized Card represents a network token.
Network tokens perform better than regular card numbers and they are not necessarily invalidated when a cardholder loses their card, or it expires.
This API returns the details of a tokenized card stored in TMS. You can use this API to check the status of a tokenized card and retrieve details such as the last four digits of the underlying card, expiration date, and card type.

```csharp
GetTokenizedCardAsync(
    string tokenizedCardId,
    string profileId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tokenizedCardId` | `string` | Template, Required | The Id of a tokenized card.<br><br>**Constraints**: *Minimum Length*: `12`, *Maximum Length*: `32` |
| `profileId` | `string` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |

## Response Type

**200**: Returns an existing tokenized card associated with the supplied Id.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetTokenizedCardResponse](../../doc/models/get-tokenized-card-response.md).

## Example Usage

```csharp
string tokenizedCardId = "tokenizedCardId2";
try
{
    ApiResponse<GetTokenizedCardResponse> result = await networkTokensController.GetTokenizedCardAsync(tokenizedCardId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetTokenizedCardException)
    {
       // TODO: Handle GetTokenizedCardException exception here
    }
    if (e is GetTokenizedCardException2Exception)
    {
       // TODO: Handle GetTokenizedCardException2Exception exception here
    }
    if (e is GetTokenizedCardException3Exception)
    {
       // TODO: Handle GetTokenizedCardException3Exception exception here
    }
    if (e is GetTokenizedCardException4Exception)
    {
       // TODO: Handle GetTokenizedCardException4Exception exception here
    }
    if (e is GetTokenizedCardException5Exception)
    {
       // TODO: Handle GetTokenizedCardException5Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | [`GetTokenizedCardException`](../../doc/models/get-tokenized-card-exception.md) |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`GetTokenizedCardException2Exception`](../../doc/models/get-tokenized-card-exception-2-exception.md) |
| 404 | Token Not Found. The Id may not exist or was entered incorrectly. | [`GetTokenizedCardException3Exception`](../../doc/models/get-tokenized-card-exception-3-exception.md) |
| 424 | Failed Dependency: e.g. The profile represented by the profile-id may not exist or the profile-id was entered incorrectly. | [`GetTokenizedCardException4Exception`](../../doc/models/get-tokenized-card-exception-4-exception.md) |
| 500 | Unexpected error. | [`GetTokenizedCardException5Exception`](../../doc/models/get-tokenized-card-exception-5-exception.md) |


# Post Tokenized Card Delete

This API attempts to delete a network token from the card association with a specified reason. |
If successful, the corresponding tokenized card will be deleted. |
The reason for deletion can be specified to provide context for the deletion operation.

```csharp
PostTokenizedCardDeleteAsync(
    string tokenizedCardId,
    string profileId = null,
    Models.PostTokenizedCardDeleteRequest postTokenizedCardDeleteRequest = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tokenizedCardId` | `string` | Template, Required | The Id of a tokenized card.<br><br>**Constraints**: *Minimum Length*: `12`, *Maximum Length*: `32` |
| `profileId` | `string` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |
| `postTokenizedCardDeleteRequest` | [`PostTokenizedCardDeleteRequest`](../../doc/models/post-tokenized-card-delete-request.md) | Body, Optional | - |

## Response Type

**204**: The request is fulfilled but does not need to return a body

`Task`

## Example Usage

```csharp
string tokenizedCardId = "tokenizedCardId2";
try
{
    await networkTokensController.PostTokenizedCardDeleteAsync(tokenizedCardId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PostTokenizedCardDeleteException)
    {
       // TODO: Handle PostTokenizedCardDeleteException exception here
    }
    if (e is PostTokenizedCardDeleteException2Exception)
    {
       // TODO: Handle PostTokenizedCardDeleteException2Exception exception here
    }
    if (e is PostTokenizedCardDeleteException3Exception)
    {
       // TODO: Handle PostTokenizedCardDeleteException3Exception exception here
    }
    if (e is PostTokenizedCardDeleteException4Exception)
    {
       // TODO: Handle PostTokenizedCardDeleteException4Exception exception here
    }
    if (e is PostTokenizedCardDeleteException5Exception)
    {
       // TODO: Handle PostTokenizedCardDeleteException5Exception exception here
    }
    if (e is PostTokenizedCardDeleteException6Exception)
    {
       // TODO: Handle PostTokenizedCardDeleteException6Exception exception here
    }
    if (e is PostTokenizedCardDeleteException7Exception)
    {
       // TODO: Handle PostTokenizedCardDeleteException7Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | [`PostTokenizedCardDeleteException`](../../doc/models/post-tokenized-card-delete-exception.md) |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`PostTokenizedCardDeleteException2Exception`](../../doc/models/post-tokenized-card-delete-exception-2-exception.md) |
| 404 | Token Not Found. The Id may not exist or was entered incorrectly. | [`PostTokenizedCardDeleteException3Exception`](../../doc/models/post-tokenized-card-delete-exception-3-exception.md) |
| 409 | Conflict. The token is linked to a Payment Instrument. | [`PostTokenizedCardDeleteException4Exception`](../../doc/models/post-tokenized-card-delete-exception-4-exception.md) |
| 410 | Token Not Available. The token has been deleted. | [`PostTokenizedCardDeleteException5Exception`](../../doc/models/post-tokenized-card-delete-exception-5-exception.md) |
| 424 | Failed Dependency: e.g. The profile represented by the profile-id may not exist or the profile-id was entered incorrectly. | [`PostTokenizedCardDeleteException6Exception`](../../doc/models/post-tokenized-card-delete-exception-6-exception.md) |
| 500 | Unexpected error. | [`PostTokenizedCardDeleteException7Exception`](../../doc/models/post-tokenized-card-delete-exception-7-exception.md) |


# Post Token Payment Credentials V3

**Payment Credentials**<br>Contains payment information such as the network token, generated TAVV cryptogram for Visa & MasterCard, dynamic CVV for Amex, or DTVV cryptogram for VISA. This latest version (v3) returns the Primary Account Number details, if the network token is not present. The response is provided in JSON Web Encryption (JWE) format. <br>Your system can use this API to retrieve the Payment Credentials for an existing Customer, Payment Instrument, Instrument Identifier or Tokenized Card.<br>Optionally, **authenticated identities** information from Passkey authentication can be provided to potentially achieve liability shift, which may result in the return of an e-commerce indicator of 5 if successful.

```csharp
PostTokenPaymentCredentialsV3Async(
    string tokenId,
    Models.PostPaymentCredentialsRequest postPaymentCredentialsRequest,
    string profileId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tokenId` | `string` | Template, Required | The Id of a token representing a Customer, Payment Instrument or Instrument Identifier.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `postPaymentCredentialsRequest` | [`PostPaymentCredentialsRequest`](../../doc/models/post-payment-credentials-request.md) | Body, Required | - |
| `profileId` | `string` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |

## Response Type

**201**: A base64 encoded JSON Web Encryption (JWE) response containing encrypted Payment Credentials.

Example JWE Header:

```json
{
  "kid": "a0eb65d572e556fddb68eb3a4078555605f7b283",
  "cty": "json",
  "typ": "JWT",
  "enc": "A256GCM",
 "alg": "RSA-OAEP-256"
}
```

When cryptogram is requested or returned by default (paymentCredentialType: CRYPTOGRAM), the response includes cryptogram and ECI values for Visa/Mastercard.
When security code is requested (paymentCredentialType: SECURITY_CODE), the response includes:

- For American Express: Dynamic Card Secure Code (DCSC) returned by default
- For Visa: DTVV cryptogram when explicitly requested<br>

The decrypted Payment Credentials response may include:

<details>
  <summary>Decrypted Payment Credentials for Tokenized Card</summary>
  
```json
{
    "_links": {
      "tokenizedCard": {
        "href": "/tms/v2/tokenized-cards/47CA8267360FD3EAE063AF598E0A5792"
      }
    },
    "tokenizedCard": {
      "id": "47CA8267360FD3EAE063AF598E0A5792",
      "state": "ACTIVE",
      "enrollmentId": "8e823a4c6cd8299ee84a19346009e901",
      "tokenReferenceId": "8009397c2f12e5d741921d5b59837701",
      "number": "4323126880354068",
      "expirationMonth": "12",
      "expirationYear": "2026",
      "type": "visa",
      "cryptogram": "AwAAAAAAWx6z/7YAAAAAgBcAAAA=",
      "eci": "07",
      "requestorId": "40010052236",
      "applicationTransactionCounter": "12345",
      "card": {
        "suffix": "6726",
        "expirationMonth": "12",
        "expirationYear": "2026",
        "expirationPrinted": true,
        "securityCodePrinted": true
      }
    },
    "issuer": {
      "paymentAccountReference": "V0010013025198559200843564380"
    }
  }
```
</details>
<details>
  <summary>Decrypted Payment Credentials for TMS Token with Tokenized Card</summary>
  
```json
{
    "_links": {
      "instrumentIdentifier": {
        "href": "/tms/v1/instrumentidentifiers/47CA82673608D3EAE063AF598E0A5792"
      },
      "tokenizedCard": {
        "href": "/tms/v2/tokenized-cards/47CA8267360FD3EAE063AF598E0A5792"
      }
    },
    "card": {
      "number": "462294XXXXXX6726"
    },
    "tokenizedCard": {
      "id": "47CA8267360FD3EAE063AF598E0A5792",
      "state": "ACTIVE",
      "enrollmentId": "8e823a4c6cd8299ee84a19346009e901",
      "tokenReferenceId": "8009397c2f12e5d741921d5b59837701",
      "number": "4323126880354068",
      "expirationMonth": "12",
      "expirationYear": "2026",
      "type": "visa",
      "cryptogram": "AwAAAAAAUbSN0KoAAAAAgBcAAAA=",
      "eci": "07",
      "requestorId": "40010052236",
      "applicationTransactionCounter": "12345",
      "card": {
        "suffix": "6726",
        "expirationMonth": "12",
        "expirationYear": "2026",
        "expirationPrinted": true,
        "securityCodePrinted": true
      }
    },
    "issuer": {
      "paymentAccountReference": "V0010013025198559200843564380"
    }
  }
```
</details>
<details>
  <summary>Decrypted Payment Credentials for TMS Token without Tokenized Card</summary>
  
```json
{
    "_links": {
      "paymentInstruments": {
        "href": "/tms/v1/paymentinstruments/49133768477C678CE063AF598E0AD7CB"
      },
      "instrumentIdentifier": {
        "href": "/tms/v1/instrumentidentifiers/490DC5B225867B0EE063AF598E0A0174"
      }
    },
    "card": {
      "number": "462294XXXXXX6791",
      "expirationMonth": "12",
      "expirationYear": "2030",
      "type": "001"
    },
    "billTo": {
      "firstName": "MM",
      "lastName": "Doe",
      "company": "Visa",
      "address1": "1 Market St",
      "locality": "san francisco",
      "administrativeArea": "CA",
      "postalCode": "94105",
      "country": "US",
      "email": "test@cybs.com",
      "phoneNumber": "4158880000"
    }
  }
```
</details>
This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PostTokenPaymentCredentialsV3Response](../../doc/models/post-token-payment-credentials-v3-response.md).

## Example Usage

```csharp
string tokenId = "tokenId0";
PostPaymentCredentialsRequest postPaymentCredentialsRequest = new PostPaymentCredentialsRequest
{
    PaymentCredentialType = "CRYPTOGRAM",
    TransactionType = "ECOM",
    ClientCorrelationId = "ad30cf0c-b825-42ca-806c-bf06094b0b15",
};

try
{
    ApiResponse<PostTokenPaymentCredentialsV3Response> result = await networkTokensController.PostTokenPaymentCredentialsV3Async(
        tokenId,
        postPaymentCredentialsRequest
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PostTokenPaymentCredentialsV3Exception)
    {
       // TODO: Handle PostTokenPaymentCredentialsV3Exception exception here
    }
    if (e is PostTokenPaymentCredentialsV3Exception1Exception)
    {
       // TODO: Handle PostTokenPaymentCredentialsV3Exception1Exception exception here
    }
    if (e is PostTokenPaymentCredentialsV3Exception2Exception)
    {
       // TODO: Handle PostTokenPaymentCredentialsV3Exception2Exception exception here
    }
    if (e is PostTokenPaymentCredentialsV3Exception3Exception)
    {
       // TODO: Handle PostTokenPaymentCredentialsV3Exception3Exception exception here
    }
    if (e is PostTokenPaymentCredentialsV3Exception4Exception)
    {
       // TODO: Handle PostTokenPaymentCredentialsV3Exception4Exception exception here
    }
    if (e is PostTokenPaymentCredentialsV3Exception5Exception)
    {
       // TODO: Handle PostTokenPaymentCredentialsV3Exception5Exception exception here
    }
    if (e is PostTokenPaymentCredentialsV3Exception6Exception)
    {
       // TODO: Handle PostTokenPaymentCredentialsV3Exception6Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | [`PostTokenPaymentCredentialsV3Exception`](../../doc/models/post-token-payment-credentials-v3-exception.md) |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`PostTokenPaymentCredentialsV3Exception1Exception`](../../doc/models/post-token-payment-credentials-v3-exception-1-exception.md) |
| 404 | Token Not Found. The Id may not exist or was entered incorrectly. | [`PostTokenPaymentCredentialsV3Exception2Exception`](../../doc/models/post-token-payment-credentials-v3-exception-2-exception.md) |
| 409 | Conflict. The token is linked to a Payment Instrument. | [`PostTokenPaymentCredentialsV3Exception3Exception`](../../doc/models/post-token-payment-credentials-v3-exception-3-exception.md) |
| 410 | Token Not Available. The token has been deleted. | [`PostTokenPaymentCredentialsV3Exception4Exception`](../../doc/models/post-token-payment-credentials-v3-exception-4-exception.md) |
| 500 | Unexpected error. | [`PostTokenPaymentCredentialsV3Exception5Exception`](../../doc/models/post-token-payment-credentials-v3-exception-5-exception.md) |
| 502 | Unexpected error. | [`PostTokenPaymentCredentialsV3Exception6Exception`](../../doc/models/post-token-payment-credentials-v3-exception-6-exception.md) |


# Post Token Payment Credentials

**Note**: This resource will be replace by [payment credentials version 3](#/paths/~1tms~1v3~1tokens~1{tokenId}~1payment-credentials/post). The SDK will remain available for now; however, it will no longer be documented or maintain in the Developer Centre.<br>
**Token**<br>A Token can represent your tokenized Customer, Payment Instrument, Instrument Identifier or Tokenized Card information.<br>
**Payment Credentials**<br>Contains payment information such as the network token, generated cryptogram for Visa & MasterCard or dynamic CVV for Amex in a JSON Web Encryption (JWE) response.<br>Your system can use this API to retrieve the Payment Credentials for an existing Customer, Payment Instrument, Instrument Identifier or Tokenized Card.<br>Optionally, **authenticated identities** information from Passkey authentication can be provided to potentially achieve liability shift, which may result in the return of an e-commerce indicator of 5 if successful.

```csharp
PostTokenPaymentCredentialsAsync(
    string tokenId,
    Models.PostPaymentCredentialsRequest postPaymentCredentialsRequest,
    string profileId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tokenId` | `string` | Template, Required | The Id of a token representing a Customer, Payment Instrument or Instrument Identifier.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `postPaymentCredentialsRequest` | [`PostPaymentCredentialsRequest`](../../doc/models/post-payment-credentials-request.md) | Body, Required | - |
| `profileId` | `string` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |

## Response Type

**201**: A base64 encoded JSON Web Encryption (JWE) response containing encrypted Payment Credentials.

Example:
{
"kid":"a0eb65d572e556fddb68eb3a4078555605f7b283",
"cty":"json",
"typ":"JWT",
"enc":"A256GCM",
"alg":"RSA-OAEP-256"
}
[Encrypted Instrument Identifier Payment Credentials]

The encrypted Payment Credentials will contain the network token and cryptogram or dynamic CVV.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type string.

## Example Usage

```csharp
string tokenId = "tokenId0";
PostPaymentCredentialsRequest postPaymentCredentialsRequest = new PostPaymentCredentialsRequest
{
    PaymentCredentialType = "CRYPTOGRAM",
    TransactionType = "ECOM",
    ClientCorrelationId = "ad30cf0c-b825-42ca-806c-bf06094b0b15",
};

try
{
    ApiResponse<string> result = await networkTokensController.PostTokenPaymentCredentialsAsync(
        tokenId,
        postPaymentCredentialsRequest
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PostTokenPaymentCredentialsException)
    {
       // TODO: Handle PostTokenPaymentCredentialsException exception here
    }
    if (e is PostTokenPaymentCredentialsException1Exception)
    {
       // TODO: Handle PostTokenPaymentCredentialsException1Exception exception here
    }
    if (e is PostTokenPaymentCredentialsException2Exception)
    {
       // TODO: Handle PostTokenPaymentCredentialsException2Exception exception here
    }
    if (e is PostTokenPaymentCredentialsException3Exception)
    {
       // TODO: Handle PostTokenPaymentCredentialsException3Exception exception here
    }
    if (e is PostTokenPaymentCredentialsException4Exception)
    {
       // TODO: Handle PostTokenPaymentCredentialsException4Exception exception here
    }
    if (e is PostTokenPaymentCredentialsException5Exception)
    {
       // TODO: Handle PostTokenPaymentCredentialsException5Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | [`PostTokenPaymentCredentialsException`](../../doc/models/post-token-payment-credentials-exception.md) |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`PostTokenPaymentCredentialsException1Exception`](../../doc/models/post-token-payment-credentials-exception-1-exception.md) |
| 404 | Token Not Found. The Id may not exist or was entered incorrectly. | [`PostTokenPaymentCredentialsException2Exception`](../../doc/models/post-token-payment-credentials-exception-2-exception.md) |
| 410 | Token Not Available. The token has been deleted. | [`PostTokenPaymentCredentialsException3Exception`](../../doc/models/post-token-payment-credentials-exception-3-exception.md) |
| 500 | Unexpected error. | [`PostTokenPaymentCredentialsException4Exception`](../../doc/models/post-token-payment-credentials-exception-4-exception.md) |
| 502 | Unexpected error. | [`PostTokenPaymentCredentialsException5Exception`](../../doc/models/post-token-payment-credentials-exception-5-exception.md) |


# Get Card Art Asset

Retrieves Card Art for a specific Instrument Identifier. The Card Art is a visual representation of the cardholder's payment card.
Card Art is only available if a Network Token is successfully provisioned.

```csharp
GetCardArtAssetAsync(
    string instrumentIdentifierId,
    Models.TokenProvider tokenProvider,
    Models.AssetType assetType)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `instrumentIdentifierId` | `string` | Template, Required | The Id of an Instrument Identifier.<br><br>**Constraints**: *Minimum Length*: `12`, *Maximum Length*: `32` |
| `tokenProvider` | [`TokenProvider`](../../doc/models/token-provider.md) | Template, Required | The token provider. |
| `assetType` | [`AssetType`](../../doc/models/asset-type.md) | Template, Required | The type of asset. |

## Response Type

**200**: Returns the Card Art Asset Content of a Network Token

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetCardArtAssetResponse](../../doc/models/get-card-art-asset-response.md).

## Example Usage

```csharp
string instrumentIdentifierId = "instrumentIdentifierId0";
TokenProvider tokenProvider = TokenProvider.Amex;
AssetType assetType = AssetType.Issuerlogo;
try
{
    ApiResponse<GetCardArtAssetResponse> result = await networkTokensController.GetCardArtAssetAsync(
        instrumentIdentifierId,
        tokenProvider,
        assetType
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Issuer Life Cycle Simulation

**Lifecycle Management Events**<br>Simulates an issuer life cycle manegement event for updates on the tokenized card.
The events that can be simulated are:

- Token status changes (e.g. active, suspended, deleted)
- Updates to the underlying card, including card art changes, expiration date changes, and card number suffix.
  **Note:** This is only available in CAS environment.

```csharp
PostIssuerLifeCycleSimulationAsync(
    string profileId,
    string tokenizedCardId,
    Models.PostIssuerLifeCycleSimulationRequest postIssuerLifeCycleSimulationRequest)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `profileId` | `string` | Header, Required | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |
| `tokenizedCardId` | `string` | Template, Required | The Id of a tokenized card.<br><br>**Constraints**: *Minimum Length*: `12`, *Maximum Length*: `32` |
| `postIssuerLifeCycleSimulationRequest` | [`PostIssuerLifeCycleSimulationRequest`](../../doc/models/post-issuer-life-cycle-simulation-request.md) | Body, Required | - |

## Response Type

**204**: The request is fulfilled but does not need to return a body

`Task`

## Example Usage

```csharp
string profileId = "profile-id0";
string tokenizedCardId = "tokenizedCardId2";
PostIssuerLifeCycleSimulationRequest postIssuerLifeCycleSimulationRequest = new PostIssuerLifeCycleSimulationRequest
{
};

try
{
    await networkTokensController.PostIssuerLifeCycleSimulationAsync(
        profileId,
        tokenizedCardId,
        postIssuerLifeCycleSimulationRequest
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PostIssuerLifeCycleSimulationException)
    {
       // TODO: Handle PostIssuerLifeCycleSimulationException exception here
    }
    if (e is PostIssuerLifeCycleSimulationException2Exception)
    {
       // TODO: Handle PostIssuerLifeCycleSimulationException2Exception exception here
    }
    if (e is PostIssuerLifeCycleSimulationException3Exception)
    {
       // TODO: Handle PostIssuerLifeCycleSimulationException3Exception exception here
    }
    if (e is PostIssuerLifeCycleSimulationException4Exception)
    {
       // TODO: Handle PostIssuerLifeCycleSimulationException4Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | [`PostIssuerLifeCycleSimulationException`](../../doc/models/post-issuer-life-cycle-simulation-exception.md) |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`PostIssuerLifeCycleSimulationException2Exception`](../../doc/models/post-issuer-life-cycle-simulation-exception-2-exception.md) |
| 404 | Token Not Found. The Id may not exist or was entered incorrectly. | [`PostIssuerLifeCycleSimulationException3Exception`](../../doc/models/post-issuer-life-cycle-simulation-exception-3-exception.md) |
| 500 | Unexpected error. | [`PostIssuerLifeCycleSimulationException4Exception`](../../doc/models/post-issuer-life-cycle-simulation-exception-4-exception.md) |

