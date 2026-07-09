# Payer Authentication

```csharp
PayerAuthenticationController payerAuthenticationController = client.PayerAuthenticationController;
```

## Class Name

`PayerAuthenticationController`

## Methods

* [Payer Auth Setup](../../doc/controllers/payer-authentication.md#payer-auth-setup)
* [Check Payer Auth Enrollment](../../doc/controllers/payer-authentication.md#check-payer-auth-enrollment)
* [Validate Authentication Results](../../doc/controllers/payer-authentication.md#validate-authentication-results)


# Payer Auth Setup

A new service for Merchants to get reference_id for Digital Wallets to use in place of BIN number in Cardinal. Set up file while authenticating with Cardinal. This service should be called by Merchant when payment instrument chosen or changes. This service has to be called before enrollment check. The availability of API features for a merchant may depend on the portfolio configuration and may need to be enabled at the portfolio level before they can be added to merchant accounts.

```csharp
PayerAuthSetupAsync(
    Models.PayerAuthSetupRequest payerAuthSetupRequest)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payerAuthSetupRequest` | [`PayerAuthSetupRequest`](../../doc/models/payer-auth-setup-request.md) | Body, Required | - |

## Response Type

**201**: Setup completed

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.RiskV1AuthenticationSetupsPost201Response](../../doc/models/risk-v1-authentication-setups-post-201-response.md).

## Example Usage

```csharp
PayerAuthSetupRequest payerAuthSetupRequest = new PayerAuthSetupRequest
{
};

try
{
    ApiResponse<RiskV1AuthenticationSetupsPost201Response> result = await payerAuthenticationController.PayerAuthSetupAsync(payerAuthSetupRequest);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is RiskV1AuthenticationsPost400ResponseException)
    {
       // TODO: Handle RiskV1AuthenticationsPost400ResponseException exception here
    }
    if (e is RiskV1AuthenticationsPost502ResponseException)
    {
       // TODO: Handle RiskV1AuthenticationsPost502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request | [`RiskV1AuthenticationsPost400ResponseException`](../../doc/models/risk-v1-authentications-post-400-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`RiskV1AuthenticationsPost502ResponseException`](../../doc/models/risk-v1-authentications-post-502-response-exception.md) |


# Check Payer Auth Enrollment

This call verifies that the card is enrolled in a card authentication program.

```csharp
CheckPayerAuthEnrollmentAsync(
    Models.CheckPayerAuthEnrollmentRequest checkPayerAuthEnrollmentRequest)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `checkPayerAuthEnrollmentRequest` | [`CheckPayerAuthEnrollmentRequest`](../../doc/models/check-payer-auth-enrollment-request.md) | Body, Required | - |

## Response Type

**201**: Successful response

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.RiskV1AuthenticationsPost201Response](../../doc/models/risk-v1-authentications-post-201-response.md).

## Example Usage

```csharp
CheckPayerAuthEnrollmentRequest checkPayerAuthEnrollmentRequest = new CheckPayerAuthEnrollmentRequest
{
};

try
{
    ApiResponse<RiskV1AuthenticationsPost201Response> result = await payerAuthenticationController.CheckPayerAuthEnrollmentAsync(checkPayerAuthEnrollmentRequest);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is RiskV1AuthenticationsPost400Response2Exception)
    {
       // TODO: Handle RiskV1AuthenticationsPost400Response2Exception exception here
    }
    if (e is RiskV1AuthenticationsPost502ResponseException)
    {
       // TODO: Handle RiskV1AuthenticationsPost502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request | [`RiskV1AuthenticationsPost400Response2Exception`](../../doc/models/risk-v1-authentications-post-400-response-2-exception.md) |
| 502 | Unexpected system error or system timeout. | [`RiskV1AuthenticationsPost502ResponseException`](../../doc/models/risk-v1-authentications-post-502-response-exception.md) |


# Validate Authentication Results

This call retrieves and validates the authentication results from issuer and allows the merchant to proceed with processing the payment.

```csharp
ValidateAuthenticationResultsAsync(
    Models.ValidateRequest validateRequest)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `validateRequest` | [`ValidateRequest`](../../doc/models/validate-request.md) | Body, Required | - |

## Response Type

**201**: Successful response

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.RiskV1AuthenticationResultsPost201Response](../../doc/models/risk-v1-authentication-results-post-201-response.md).

## Example Usage

```csharp
ValidateRequest validateRequest = new ValidateRequest
{
};

try
{
    ApiResponse<RiskV1AuthenticationResultsPost201Response> result = await payerAuthenticationController.ValidateAuthenticationResultsAsync(validateRequest);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is RiskV1AuthenticationResultsPost400ResponseException)
    {
       // TODO: Handle RiskV1AuthenticationResultsPost400ResponseException exception here
    }
    if (e is RiskV1AuthenticationResultsPost502ResponseException)
    {
       // TODO: Handle RiskV1AuthenticationResultsPost502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`RiskV1AuthenticationResultsPost400ResponseException`](../../doc/models/risk-v1-authentication-results-post-400-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`RiskV1AuthenticationResultsPost502ResponseException`](../../doc/models/risk-v1-authentication-results-post-502-response-exception.md) |

