# Verification

```csharp
VerificationController verificationController = client.VerificationController;
```

## Class Name

`VerificationController`

## Methods

* [Verify Customer Address](../../doc/controllers/verification.md#verify-customer-address)
* [Validate Export Compliance](../../doc/controllers/verification.md#validate-export-compliance)


# Verify Customer Address

This call verifies that the customer address submitted is valid.

```csharp
VerifyCustomerAddressAsync(
    Models.VerifyCustomerAddressRequest verifyCustomerAddressRequest)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `verifyCustomerAddressRequest` | [`VerifyCustomerAddressRequest`](../../doc/models/verify-customer-address-request.md) | Body, Required | - |

## Response Type

**201**: Successful response

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.RiskV1AddressVerificationsPost201Response](../../doc/models/risk-v1-address-verifications-post-201-response.md).

## Example Usage

```csharp
VerifyCustomerAddressRequest verifyCustomerAddressRequest = new VerifyCustomerAddressRequest
{
};

try
{
    ApiResponse<RiskV1AddressVerificationsPost201Response> result = await verificationController.VerifyCustomerAddressAsync(verifyCustomerAddressRequest);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is RiskV1AddressVerificationsPost400ResponseException)
    {
       // TODO: Handle RiskV1AddressVerificationsPost400ResponseException exception here
    }
    if (e is RiskV1AddressVerificationsPost502ResponseException)
    {
       // TODO: Handle RiskV1AddressVerificationsPost502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request | [`RiskV1AddressVerificationsPost400ResponseException`](../../doc/models/risk-v1-address-verifications-post-400-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`RiskV1AddressVerificationsPost502ResponseException`](../../doc/models/risk-v1-address-verifications-post-502-response-exception.md) |


# Validate Export Compliance

This call checks customer data against specified watch lists to ensure export compliance.

```csharp
ValidateExportComplianceAsync(
    Models.ValidateExportComplianceRequest validateExportComplianceRequest)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `validateExportComplianceRequest` | [`ValidateExportComplianceRequest`](../../doc/models/validate-export-compliance-request.md) | Body, Required | - |

## Response Type

**201**: Successful response

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.RiskV1ExportComplianceInquiriesPost201Response](../../doc/models/risk-v1-export-compliance-inquiries-post-201-response.md).

## Example Usage

```csharp
ValidateExportComplianceRequest validateExportComplianceRequest = new ValidateExportComplianceRequest
{
};

try
{
    ApiResponse<RiskV1ExportComplianceInquiriesPost201Response> result = await verificationController.ValidateExportComplianceAsync(validateExportComplianceRequest);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is RiskV1ExportComplianceInquiriesPost400ResponseException)
    {
       // TODO: Handle RiskV1ExportComplianceInquiriesPost400ResponseException exception here
    }
    if (e is RiskV1ExportComplianceInquiriesPost502ResponseException)
    {
       // TODO: Handle RiskV1ExportComplianceInquiriesPost502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`RiskV1ExportComplianceInquiriesPost400ResponseException`](../../doc/models/risk-v1-export-compliance-inquiries-post-400-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`RiskV1ExportComplianceInquiriesPost502ResponseException`](../../doc/models/risk-v1-export-compliance-inquiries-post-502-response-exception.md) |

