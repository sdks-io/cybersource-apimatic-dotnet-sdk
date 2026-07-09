# Payment Instrument

```csharp
PaymentInstrumentController paymentInstrumentController = client.PaymentInstrumentController;
```

## Class Name

`PaymentInstrumentController`

## Methods

* [Post Payment Instrument](../../doc/controllers/payment-instrument.md#post-payment-instrument)
* [Get Payment Instrument](../../doc/controllers/payment-instrument.md#get-payment-instrument)
* [Patch Payment Instrument](../../doc/controllers/payment-instrument.md#patch-payment-instrument)
* [Delete Payment Instrument](../../doc/controllers/payment-instrument.md#delete-payment-instrument)


# Post Payment Instrument

|  |  |  |
| --- | --- | --- |
|**Standalone Payment Instruments**<br>A Payment Instrument represents tokenized payment information such as expiration date, billing address & card type.<br>A Payment Instrument token does not store the card number. A Payment Instrument is associated with an [Instrument Identifier](#token-management_instrument-identifier_create-an-instrument-identifier) that represents either a payment card number, or in the case of an ACH bank account, the routing and account number.<br>**Standalone Payment Instruments do not belong to a [Customer](#token-management_customer_create-a-customer).**<br><br>**Creating a Payment Instrument**<br>It is recommended you [create a Payment Instrument via a Payment Authorization](#payments_payments_process-a-payment_samplerequests-dropdown_authorization-with-token-create_authorization-with-customer-token-creation_liveconsole-tab-request-body), this can be for a zero amount.<br>In Europe: You should perform Payer Authentication alongside the Authorization.|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|**Payment Network Tokens**<br>Network tokens perform better than regular card numbers and they are not necessarily invalidated when a cardholder loses their card, or it expires.<br>A Payment Network Token will be automatically created and used in future payments if you are enabled for the service.<br>A Payment Network Token can also be [provisioned for an existing Instrument Identifier](#token-management_instrument-identifier_enroll-an-instrument-identifier-for-payment-network-token).<br>For more information about Payment Network Tokens see the Developer Guide.<br><br>**Payments with Payment Instruments**<br>To perform a payment with a particular Payment Instrument specify the [Payment Instrument in the payment request](#payments_payments_process-a-payment_samplerequests-dropdown_authorization-using-tokens_authorization-with-customer-payment-instrument-and-shipping-address-token-id_liveconsole-tab-request-body).

```csharp
PostPaymentInstrumentAsync(
    Models.PostPaymentInstrumentRequest postPaymentInstrumentRequest,
    string profileId = null,
    bool? retrieveBinDetails = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `postPaymentInstrumentRequest` | [`PostPaymentInstrumentRequest`](../../doc/models/post-payment-instrument-request.md) | Body, Required | - |
| `profileId` | `string` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |
| `retrieveBinDetails` | `bool?` | Query, Optional | Retrieve the Bin Details of PAN or network token |

## Response Type

**201**: Returns an existing Payment Instrument associated with the supplied Id.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PaymentInstrument11](../../doc/models/payment-instrument-11.md).

## Example Usage

```csharp
PostPaymentInstrumentRequest postPaymentInstrumentRequest = new PostPaymentInstrumentRequest
{
};

try
{
    ApiResponse<PaymentInstrument11> result = await paymentInstrumentController.PostPaymentInstrumentAsync(postPaymentInstrumentRequest);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PostPaymentInstrumentException)
    {
       // TODO: Handle PostPaymentInstrumentException exception here
    }
    if (e is PostPaymentInstrumentException2Exception)
    {
       // TODO: Handle PostPaymentInstrumentException2Exception exception here
    }
    if (e is PostPaymentInstrumentException3Exception)
    {
       // TODO: Handle PostPaymentInstrumentException3Exception exception here
    }
    if (e is PostPaymentInstrumentException4Exception)
    {
       // TODO: Handle PostPaymentInstrumentException4Exception exception here
    }
    if (e is PostPaymentInstrumentException5Exception)
    {
       // TODO: Handle PostPaymentInstrumentException5Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | [`PostPaymentInstrumentException`](../../doc/models/post-payment-instrument-exception.md) |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`PostPaymentInstrumentException2Exception`](../../doc/models/post-payment-instrument-exception-2-exception.md) |
| 409 | Conflict. The token is linked to a Payment Instrument. | [`PostPaymentInstrumentException3Exception`](../../doc/models/post-payment-instrument-exception-3-exception.md) |
| 424 | Failed Dependency: e.g. The profile represented by the profile-id may not exist or the profile-id was entered incorrectly. | [`PostPaymentInstrumentException4Exception`](../../doc/models/post-payment-instrument-exception-4-exception.md) |
| 500 | Unexpected error. | [`PostPaymentInstrumentException5Exception`](../../doc/models/post-payment-instrument-exception-5-exception.md) |


# Get Payment Instrument

|  |  |  |
| --- | --- | --- |
|**Standalone Payment Instruments**<br>A Payment Instrument represents tokenized payment information such as expiration date, billing address & card type.<br>A Payment Instrument token does not store the card number. A Payment Instrument is associated with an [Instrument Identifier](#token-management_instrument-identifier_create-an-instrument-identifier) that represents either a payment card number, or in the case of an ACH bank account, the routing and account number.<br>**Standalone Payment Instruments do not belong to a [Customer](#token-management_customer_create-a-customer).**|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|**Retrieving a Payment Instrument**<br>Your system can use this API to retrieve an existing Payment Instrument.<br>To perform a payment with a particular Payment Instrument simply specify the [Payment Instrument Id in the payments request](#payments_payments_process-a-payment_samplerequests-dropdown_authorization-using-tokens_authorization-with-customer-payment-instrument-and-shipping-address-token-id_liveconsole-tab-request-body).

```csharp
GetPaymentInstrumentAsync(
    string paymentInstrumentId,
    string profileId = null,
    bool? retrieveBinDetails = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `paymentInstrumentId` | `string` | Template, Required | The Id of a payment instrument.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `profileId` | `string` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |
| `retrieveBinDetails` | `bool?` | Query, Optional | Retrieve the Bin Details of PAN or network token |

## Response Type

**200**: Returns an existing Payment Instrument associated with the supplied Id.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PaymentInstrument11](../../doc/models/payment-instrument-11.md).

## Example Usage

```csharp
string paymentInstrumentId = "paymentInstrumentId2";
try
{
    ApiResponse<PaymentInstrument11> result = await paymentInstrumentController.GetPaymentInstrumentAsync(paymentInstrumentId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetPaymentInstrumentException)
    {
       // TODO: Handle GetPaymentInstrumentException exception here
    }
    if (e is GetPaymentInstrumentException2Exception)
    {
       // TODO: Handle GetPaymentInstrumentException2Exception exception here
    }
    if (e is GetPaymentInstrumentException3Exception)
    {
       // TODO: Handle GetPaymentInstrumentException3Exception exception here
    }
    if (e is GetPaymentInstrumentException4Exception)
    {
       // TODO: Handle GetPaymentInstrumentException4Exception exception here
    }
    if (e is GetPaymentInstrumentException5Exception)
    {
       // TODO: Handle GetPaymentInstrumentException5Exception exception here
    }
    if (e is GetPaymentInstrumentException6Exception)
    {
       // TODO: Handle GetPaymentInstrumentException6Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | [`GetPaymentInstrumentException`](../../doc/models/get-payment-instrument-exception.md) |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`GetPaymentInstrumentException2Exception`](../../doc/models/get-payment-instrument-exception-2-exception.md) |
| 404 | Token Not Found. The Id may not exist or was entered incorrectly. | [`GetPaymentInstrumentException3Exception`](../../doc/models/get-payment-instrument-exception-3-exception.md) |
| 410 | Token Not Available. The token has been deleted. | [`GetPaymentInstrumentException4Exception`](../../doc/models/get-payment-instrument-exception-4-exception.md) |
| 424 | Failed Dependency: e.g. The profile represented by the profile-id may not exist or the profile-id was entered incorrectly. | [`GetPaymentInstrumentException5Exception`](../../doc/models/get-payment-instrument-exception-5-exception.md) |
| 500 | Unexpected error. | [`GetPaymentInstrumentException6Exception`](../../doc/models/get-payment-instrument-exception-6-exception.md) |


# Patch Payment Instrument

|  |  |  |
| --- | --- | --- |
|**Standalone Payment Instruments**<br>A Payment Instrument represents tokenized payment information such as expiration date, billing address & card type.<br>A Payment Instrument token does not store the card number. A Payment Instrument is associated with an [Instrument Identifier](#token-management_instrument-identifier_create-an-instrument-identifier) that represents either a payment card number, or in the case of an ACH bank account, the routing and account number.<br>**Standalone Payment Instruments do not belong to a [Customer](#token-management_customer_create-a-customer).**|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|**Updating a Payment Instrument**<br>Your system can use this API to update an existing Payment Instrument.

```csharp
PatchPaymentInstrumentAsync(
    string paymentInstrumentId,
    Models.PatchPaymentInstrumentRequest patchPaymentInstrumentRequest,
    string profileId = null,
    bool? retrieveBinDetails = null,
    string ifMatch = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `paymentInstrumentId` | `string` | Template, Required | The Id of a payment instrument.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `patchPaymentInstrumentRequest` | [`PatchPaymentInstrumentRequest`](../../doc/models/patch-payment-instrument-request.md) | Body, Required | - |
| `profileId` | `string` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |
| `retrieveBinDetails` | `bool?` | Query, Optional | Retrieve the Bin Details of PAN or network token |
| `ifMatch` | `string` | Header, Optional | Contains an ETag value from a GET request to make the request conditional.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |

## Response Type

**200**: Returns an existing Payment Instrument associated with the supplied Id.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PaymentInstrument11](../../doc/models/payment-instrument-11.md).

## Example Usage

```csharp
string paymentInstrumentId = "paymentInstrumentId2";
PatchPaymentInstrumentRequest patchPaymentInstrumentRequest = new PatchPaymentInstrumentRequest
{
};

try
{
    ApiResponse<PaymentInstrument11> result = await paymentInstrumentController.PatchPaymentInstrumentAsync(
        paymentInstrumentId,
        patchPaymentInstrumentRequest
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PatchPaymentInstrumentException)
    {
       // TODO: Handle PatchPaymentInstrumentException exception here
    }
    if (e is PatchPaymentInstrumentException2Exception)
    {
       // TODO: Handle PatchPaymentInstrumentException2Exception exception here
    }
    if (e is PatchPaymentInstrumentException3Exception)
    {
       // TODO: Handle PatchPaymentInstrumentException3Exception exception here
    }
    if (e is PatchPaymentInstrumentException4Exception)
    {
       // TODO: Handle PatchPaymentInstrumentException4Exception exception here
    }
    if (e is PatchPaymentInstrumentException5Exception)
    {
       // TODO: Handle PatchPaymentInstrumentException5Exception exception here
    }
    if (e is PatchPaymentInstrumentException6Exception)
    {
       // TODO: Handle PatchPaymentInstrumentException6Exception exception here
    }
    if (e is PatchPaymentInstrumentException7Exception)
    {
       // TODO: Handle PatchPaymentInstrumentException7Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | [`PatchPaymentInstrumentException`](../../doc/models/patch-payment-instrument-exception.md) |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`PatchPaymentInstrumentException2Exception`](../../doc/models/patch-payment-instrument-exception-2-exception.md) |
| 404 | Token Not Found. The Id may not exist or was entered incorrectly. | [`PatchPaymentInstrumentException3Exception`](../../doc/models/patch-payment-instrument-exception-3-exception.md) |
| 410 | Token Not Available. The token has been deleted. | [`PatchPaymentInstrumentException4Exception`](../../doc/models/patch-payment-instrument-exception-4-exception.md) |
| 412 | Precondition Failed: The If-Match request header value does not match the current resources ETag | [`PatchPaymentInstrumentException5Exception`](../../doc/models/patch-payment-instrument-exception-5-exception.md) |
| 424 | Failed Dependency: e.g. The profile represented by the profile-id may not exist or the profile-id was entered incorrectly. | [`PatchPaymentInstrumentException6Exception`](../../doc/models/patch-payment-instrument-exception-6-exception.md) |
| 500 | Unexpected error. | [`PatchPaymentInstrumentException7Exception`](../../doc/models/patch-payment-instrument-exception-7-exception.md) |


# Delete Payment Instrument

|  |  |  |
| --- | --- | --- |
|**Standalone Payment Instruments**<br>A Payment Instrument represents tokenized payment information such as expiration date, billing address & card type.<br>A Payment Instrument token does not store the card number. A Payment Instrument is associated with an [Instrument Identifier](#token-management_instrument-identifier_create-an-instrument-identifier) that represents either a payment card number, or in the case of an ACH bank account, the routing and account number.<br>**Standalone Payment Instruments do not belong to a [Customer](#token-management_customer_create-a-customer).**|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|**Deleting a Payment Instrument**<br>Your system can use this API to delete an existing Payment Instrument.<br>Any Instrument Identifiers representing the card number will also be deleted if they are not associated with any other Payment Instruments.

```csharp
DeletePaymentInstrumentAsync(
    string paymentInstrumentId,
    string profileId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `paymentInstrumentId` | `string` | Template, Required | The Id of a payment instrument.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `profileId` | `string` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |

## Response Type

**204**: The request is fulfilled but does not need to return a body

`Task`

## Example Usage

```csharp
string paymentInstrumentId = "paymentInstrumentId2";
try
{
    await paymentInstrumentController.DeletePaymentInstrumentAsync(paymentInstrumentId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is DeletePaymentInstrumentException)
    {
       // TODO: Handle DeletePaymentInstrumentException exception here
    }
    if (e is DeletePaymentInstrumentException2Exception)
    {
       // TODO: Handle DeletePaymentInstrumentException2Exception exception here
    }
    if (e is DeletePaymentInstrumentException3Exception)
    {
       // TODO: Handle DeletePaymentInstrumentException3Exception exception here
    }
    if (e is DeletePaymentInstrumentException4Exception)
    {
       // TODO: Handle DeletePaymentInstrumentException4Exception exception here
    }
    if (e is DeletePaymentInstrumentException5Exception)
    {
       // TODO: Handle DeletePaymentInstrumentException5Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`DeletePaymentInstrumentException`](../../doc/models/delete-payment-instrument-exception.md) |
| 404 | Token Not Found. The Id may not exist or was entered incorrectly. | [`DeletePaymentInstrumentException2Exception`](../../doc/models/delete-payment-instrument-exception-2-exception.md) |
| 410 | Token Not Available. The token has been deleted. | [`DeletePaymentInstrumentException3Exception`](../../doc/models/delete-payment-instrument-exception-3-exception.md) |
| 424 | Failed Dependency: e.g. The profile represented by the profile-id may not exist or the profile-id was entered incorrectly. | [`DeletePaymentInstrumentException4Exception`](../../doc/models/delete-payment-instrument-exception-4-exception.md) |
| 500 | Unexpected error. | [`DeletePaymentInstrumentException5Exception`](../../doc/models/delete-payment-instrument-exception-5-exception.md) |

