# Instrument Identifier

```csharp
InstrumentIdentifierController instrumentIdentifierController = client.InstrumentIdentifierController;
```

## Class Name

`InstrumentIdentifierController`

## Methods

* [Post Instrument Identifier](../../doc/controllers/instrument-identifier.md#post-instrument-identifier)
* [Get Instrument Identifier](../../doc/controllers/instrument-identifier.md#get-instrument-identifier)
* [Patch Instrument Identifier](../../doc/controllers/instrument-identifier.md#patch-instrument-identifier)
* [Delete Instrument Identifier](../../doc/controllers/instrument-identifier.md#delete-instrument-identifier)
* [Get Instrument Identifier Payment Instruments List](../../doc/controllers/instrument-identifier.md#get-instrument-identifier-payment-instruments-list)
* [Post Instrument Identifier Enrollment](../../doc/controllers/instrument-identifier.md#post-instrument-identifier-enrollment)


# Post Instrument Identifier

|  |  |  |
| --- | --- | --- |
|**Instrument Identifiers**<br>An Instrument Identifier represents either a card number, or in the case of an ACH bank account, the routing and account number.<br>The same token Id is returned for a specific card number or bank account & routing number allowing the Instrument Identifier Id to be used for cross-channel payment tracking.<br>An Instrument Identifier can exist independently but also be associated with a [Customer Payment Instrument](#token-management_customer-payment-instrument_create-a-customer-payment-instrument) or [Standalone Payment Instrument](#token-management_payment-instrument_create-a-payment-instrument).<br><br>**Creating an Instrument Identifier**<br>It is recommended you [create an Instrument Identifier via a Payment Authorization](#payments_payments_process-a-payment_samplerequests-dropdown_authorization-with-token-create_authorization-with-instrument-identifier-token-creation_liveconsole-tab-request-body), this can be for a zero amount.<br>An Instrument Identifier will also be created if you [create a Customer via a Payment Authorization](#payments_payments_process-a-payment_samplerequests-dropdown_authorization-with-token-create_authorization-with-customer-token-creation_liveconsole-tab-request-body)<br>In Europe: You should perform Payer Authentication alongside the Authorization.|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|**Payment Network Tokens**<br>Network tokens perform better than regular card numbers and they are not necessarily invalidated when a cardholder loses their card, or it expires.<br>A Payment Network Token will be automatically created and used in future payments if you are enabled for the service.<br>A Payment Network Token can also be [provisioned for an existing Instrument Identifier](#token-management_instrument-identifier_enroll-an-instrument-identifier-for-payment-network-token).<br>For more information about Payment Network Tokens see the Developer Guide.<br><br>**Payments with Instrument Identifiers**<br>To perform a payment with an Instrument Identifier simply specify the [Instrument Identifier Id in the payments request along with the expiration date, card type, & billing address](#payments_payments_process-a-payment_samplerequests-dropdown_authorization-using-tokens_authorization-with-instrument-identifier-token-id_liveconsole-tab-request-body).<br>When an Instrument Identifier is used in a payment the **_previousTransactionId_** and **_originalAuthorizedAmount_** values are automatically recorded.<br>These values will be added for you to future Merchant Initiated Transaction payments.

```csharp
PostInstrumentIdentifierAsync(
    Models.PostInstrumentIdentifierRequest postInstrumentIdentifierRequest,
    string profileId = null,
    bool? retrieveBinDetails = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `postInstrumentIdentifierRequest` | [`PostInstrumentIdentifierRequest`](../../doc/models/post-instrument-identifier-request.md) | Body, Required | Specify either a Card, Bank Account or Enrollable Card |
| `profileId` | `string` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |
| `retrieveBinDetails` | `bool?` | Query, Optional | Retrieve the Bin Details of PAN or network token |

## Response Type

**200**: Returns an existing Instrument Identifier associated with the supplied Id.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PostInstrumentIdentifierResponse](../../doc/models/post-instrument-identifier-response.md).

## Example Usage

```csharp
PostInstrumentIdentifierRequest postInstrumentIdentifierRequest = new PostInstrumentIdentifierRequest
{
};

try
{
    ApiResponse<PostInstrumentIdentifierResponse> result = await instrumentIdentifierController.PostInstrumentIdentifierAsync(postInstrumentIdentifierRequest);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PostInstrumentIdentifierException)
    {
       // TODO: Handle PostInstrumentIdentifierException exception here
    }
    if (e is PostInstrumentIdentifierException2Exception)
    {
       // TODO: Handle PostInstrumentIdentifierException2Exception exception here
    }
    if (e is PostInstrumentIdentifierException3Exception)
    {
       // TODO: Handle PostInstrumentIdentifierException3Exception exception here
    }
    if (e is PostInstrumentIdentifierException4Exception)
    {
       // TODO: Handle PostInstrumentIdentifierException4Exception exception here
    }
    if (e is PostInstrumentIdentifierException5Exception)
    {
       // TODO: Handle PostInstrumentIdentifierException5Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | [`PostInstrumentIdentifierException`](../../doc/models/post-instrument-identifier-exception.md) |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`PostInstrumentIdentifierException2Exception`](../../doc/models/post-instrument-identifier-exception-2-exception.md) |
| 409 | Conflict. The token is linked to a Payment Instrument. | [`PostInstrumentIdentifierException3Exception`](../../doc/models/post-instrument-identifier-exception-3-exception.md) |
| 424 | Failed Dependency: e.g. The profile represented by the profile-id may not exist or the profile-id was entered incorrectly. | [`PostInstrumentIdentifierException4Exception`](../../doc/models/post-instrument-identifier-exception-4-exception.md) |
| 500 | Unexpected error. | [`PostInstrumentIdentifierException5Exception`](../../doc/models/post-instrument-identifier-exception-5-exception.md) |


# Get Instrument Identifier

|  |  |  |
| --- | --- | --- |
|**Instrument Identifiers**<br>An Instrument Identifier represents either a card number, or in the case of an ACH bank account, the routing and account number.<br>The same token Id is returned for a specific card number or bank account & routing number allowing the Instrument Identifier Id to be used for cross-channel payment tracking.<br>An Instrument Identifier can exist independently but also be associated with a [Customer Payment Instrument](#token-management_customer-payment-instrument_create-a-customer-payment-instrument) or [Standalone Payment Instrument](#token-management_payment-instrument_create-a-payment-instrument).<br><br>**Retrieving an Instrument Identifier**<br>Your system can use this API to retrieve an Instrument Identifier.<br>**Note: the actual card data will be masked.**<br>The Instrument Identifier will also be returned when retrieving a [Customer](#token-management_customer_retrieve-a-customer), [Customer Payment Instrument](#token-management_customer-payment-instrument_retrieve-a-customer-payment-instrument) or [Standalone Payment Instrument](#token-management_payment-instrument_retrieve-a-payment-instrument).|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|**Payment Network Tokens**<br>Network tokens perform better than regular card numbers and they are not necessarily invalidated when a cardholder loses their card, or it expires.<br>A Payment Network Token will be automatically created and used in future payments if you are enabled for the service.<br>A Payment Network Token can also be [provisioned for an existing Instrument Identifier](#token-management_instrument-identifier_enroll-an-instrument-identifier-for-payment-network-token).<br>For more information about Payment Network Tokens see the Developer Guide.<br><br>**Payments with Instrument Identifiers**<br>To perform a payment with an Instrument Identifier simply specify the [Instrument Identifier Id in the payments request along with the expiration date, card type, & billing address](#payments_payments_process-a-payment_samplerequests-dropdown_authorization-using-tokens_authorization-with-instrument-identifier-token-id_liveconsole-tab-request-body).<br>When an Instrument Identifier is used in a payment the **_previousTransactionId_** and **_originalAuthorizedAmount_** values are automatically recorded.<br>These values will be added for you to future Merchant Initiated Transaction payments.

```csharp
GetInstrumentIdentifierAsync(
    string instrumentIdentifierId,
    string profileId = null,
    bool? retrieveBinDetails = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `instrumentIdentifierId` | `string` | Template, Required | The Id of an Instrument Identifier.<br><br>**Constraints**: *Minimum Length*: `12`, *Maximum Length*: `32` |
| `profileId` | `string` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |
| `retrieveBinDetails` | `bool?` | Query, Optional | Retrieve the Bin Details of PAN or network token |

## Response Type

**200**: Returns an existing Instrument Identifier associated with the supplied Id.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetInstrumentIdentifierResponse](../../doc/models/get-instrument-identifier-response.md).

## Example Usage

```csharp
string instrumentIdentifierId = "instrumentIdentifierId0";
try
{
    ApiResponse<GetInstrumentIdentifierResponse> result = await instrumentIdentifierController.GetInstrumentIdentifierAsync(instrumentIdentifierId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetInstrumentIdentifierException)
    {
       // TODO: Handle GetInstrumentIdentifierException exception here
    }
    if (e is GetInstrumentIdentifierException2Exception)
    {
       // TODO: Handle GetInstrumentIdentifierException2Exception exception here
    }
    if (e is GetInstrumentIdentifierException3Exception)
    {
       // TODO: Handle GetInstrumentIdentifierException3Exception exception here
    }
    if (e is GetInstrumentIdentifierException4Exception)
    {
       // TODO: Handle GetInstrumentIdentifierException4Exception exception here
    }
    if (e is GetInstrumentIdentifierException5Exception)
    {
       // TODO: Handle GetInstrumentIdentifierException5Exception exception here
    }
    if (e is GetInstrumentIdentifierException6Exception)
    {
       // TODO: Handle GetInstrumentIdentifierException6Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | [`GetInstrumentIdentifierException`](../../doc/models/get-instrument-identifier-exception.md) |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`GetInstrumentIdentifierException2Exception`](../../doc/models/get-instrument-identifier-exception-2-exception.md) |
| 404 | Token Not Found. The Id may not exist or was entered incorrectly. | [`GetInstrumentIdentifierException3Exception`](../../doc/models/get-instrument-identifier-exception-3-exception.md) |
| 410 | Token Not Available. The token has been deleted. | [`GetInstrumentIdentifierException4Exception`](../../doc/models/get-instrument-identifier-exception-4-exception.md) |
| 424 | Failed Dependency: e.g. The profile represented by the profile-id may not exist or the profile-id was entered incorrectly. | [`GetInstrumentIdentifierException5Exception`](../../doc/models/get-instrument-identifier-exception-5-exception.md) |
| 500 | Unexpected error. | [`GetInstrumentIdentifierException6Exception`](../../doc/models/get-instrument-identifier-exception-6-exception.md) |


# Patch Instrument Identifier

|  |  |  |
| --- | --- | --- |
|**Instrument Identifiers**<br>An Instrument Identifier represents either a card number, or in the case of an ACH bank account, the routing and account number.<br>The same token Id is returned for a specific card number or bank account & routing number allowing the Instrument Identifier Id to be used for cross-channel payment tracking.<br>An Instrument Identifier can exist independently but also be associated with a [Customer Payment Instrument](#token-management_customer-payment-instrument_create-a-customer-payment-instrument) or [Standalone Payment Instrument](#token-management_payment-instrument_create-a-payment-instrument).|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|**Updating an Instrument Identifier**<br>When an Instrument Identifier is used in a payment the **_previousTransactionId_** and **_originalAuthorizedAmount_** values are automatically recorded.<br>These values will be added for you to future Merchant Initiated Transaction payments.<br>Your system can use this API to update these values.

```csharp
PatchInstrumentIdentifierAsync(
    string instrumentIdentifierId,
    Models.PatchInstrumentIdentifierRequest patchInstrumentIdentifierRequest,
    string profileId = null,
    bool? retrieveBinDetails = null,
    string ifMatch = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `instrumentIdentifierId` | `string` | Template, Required | The Id of an Instrument Identifier.<br><br>**Constraints**: *Minimum Length*: `12`, *Maximum Length*: `32` |
| `patchInstrumentIdentifierRequest` | [`PatchInstrumentIdentifierRequest`](../../doc/models/patch-instrument-identifier-request.md) | Body, Required | Specify the previous transaction Id to update. |
| `profileId` | `string` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |
| `retrieveBinDetails` | `bool?` | Query, Optional | Retrieve the Bin Details of PAN or network token |
| `ifMatch` | `string` | Header, Optional | Contains an ETag value from a GET request to make the request conditional.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |

## Response Type

**200**: Returns an existing Instrument Identifier associated with the supplied Id.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PatchInstrumentIdentifierResponse](../../doc/models/patch-instrument-identifier-response.md).

## Example Usage

```csharp
string instrumentIdentifierId = "instrumentIdentifierId0";
PatchInstrumentIdentifierRequest patchInstrumentIdentifierRequest = new PatchInstrumentIdentifierRequest
{
};

try
{
    ApiResponse<PatchInstrumentIdentifierResponse> result = await instrumentIdentifierController.PatchInstrumentIdentifierAsync(
        instrumentIdentifierId,
        patchInstrumentIdentifierRequest
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PatchInstrumentIdentifierException)
    {
       // TODO: Handle PatchInstrumentIdentifierException exception here
    }
    if (e is PatchInstrumentIdentifierException2Exception)
    {
       // TODO: Handle PatchInstrumentIdentifierException2Exception exception here
    }
    if (e is PatchInstrumentIdentifierException3Exception)
    {
       // TODO: Handle PatchInstrumentIdentifierException3Exception exception here
    }
    if (e is PatchInstrumentIdentifierException4Exception)
    {
       // TODO: Handle PatchInstrumentIdentifierException4Exception exception here
    }
    if (e is PatchInstrumentIdentifierException5Exception)
    {
       // TODO: Handle PatchInstrumentIdentifierException5Exception exception here
    }
    if (e is PatchInstrumentIdentifierException6Exception)
    {
       // TODO: Handle PatchInstrumentIdentifierException6Exception exception here
    }
    if (e is PatchInstrumentIdentifierException7Exception)
    {
       // TODO: Handle PatchInstrumentIdentifierException7Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | [`PatchInstrumentIdentifierException`](../../doc/models/patch-instrument-identifier-exception.md) |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`PatchInstrumentIdentifierException2Exception`](../../doc/models/patch-instrument-identifier-exception-2-exception.md) |
| 404 | Token Not Found. The Id may not exist or was entered incorrectly. | [`PatchInstrumentIdentifierException3Exception`](../../doc/models/patch-instrument-identifier-exception-3-exception.md) |
| 410 | Token Not Available. The token has been deleted. | [`PatchInstrumentIdentifierException4Exception`](../../doc/models/patch-instrument-identifier-exception-4-exception.md) |
| 412 | Precondition Failed: The If-Match request header value does not match the current resources ETag | [`PatchInstrumentIdentifierException5Exception`](../../doc/models/patch-instrument-identifier-exception-5-exception.md) |
| 424 | Failed Dependency: e.g. The profile represented by the profile-id may not exist or the profile-id was entered incorrectly. | [`PatchInstrumentIdentifierException6Exception`](../../doc/models/patch-instrument-identifier-exception-6-exception.md) |
| 500 | Unexpected error. | [`PatchInstrumentIdentifierException7Exception`](../../doc/models/patch-instrument-identifier-exception-7-exception.md) |


# Delete Instrument Identifier

|  |  |  |
| --- | --- | --- |
|**Instrument Identifiers**<br>An Instrument Identifier represents either a card number, or in the case of an ACH bank account, the routing <br>and account numbers.<br>The same token Id is returned for a specific card number or bank account & routing number allowing the <br>Instrument Identifier Id to be used for cross-channel payment tracking.<br>An Instrument Identifier can exist independently but also be associated with a [Customer Payment Instrument](#token-management_customer-payment-instrument_create-a-customer-payment-instrument) <br>or [Standalone Payment Instrument](#token-management_payment-instrument_create-a-payment-instrument).|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|**Deleting an Instrument Identifier**<br>Your system can use this API to delete an existing Instrument Identifier.<br>An Instrument Identifier cannot be deleted if it is linked to any Payment Instruments.<br>You can [retrieve all Payment Instruments associated with an Instrument Identifier](#token-management_instrument-identifier_list-payment-instruments-for-an-instrument-identifier).

```csharp
DeleteInstrumentIdentifierAsync(
    string instrumentIdentifierId,
    string profileId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `instrumentIdentifierId` | `string` | Template, Required | The Id of an Instrument Identifier.<br><br>**Constraints**: *Minimum Length*: `12`, *Maximum Length*: `32` |
| `profileId` | `string` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |

## Response Type

**204**: The request is fulfilled but does not need to return a body

`Task`

## Example Usage

```csharp
string instrumentIdentifierId = "instrumentIdentifierId0";
try
{
    await instrumentIdentifierController.DeleteInstrumentIdentifierAsync(instrumentIdentifierId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is DeleteInstrumentIdentifierException)
    {
       // TODO: Handle DeleteInstrumentIdentifierException exception here
    }
    if (e is DeleteInstrumentIdentifierException2Exception)
    {
       // TODO: Handle DeleteInstrumentIdentifierException2Exception exception here
    }
    if (e is DeleteInstrumentIdentifierException3Exception)
    {
       // TODO: Handle DeleteInstrumentIdentifierException3Exception exception here
    }
    if (e is DeleteInstrumentIdentifierException4Exception)
    {
       // TODO: Handle DeleteInstrumentIdentifierException4Exception exception here
    }
    if (e is DeleteInstrumentIdentifierException5Exception)
    {
       // TODO: Handle DeleteInstrumentIdentifierException5Exception exception here
    }
    if (e is DeleteInstrumentIdentifierException6Exception)
    {
       // TODO: Handle DeleteInstrumentIdentifierException6Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`DeleteInstrumentIdentifierException`](../../doc/models/delete-instrument-identifier-exception.md) |
| 404 | Token Not Found. The Id may not exist or was entered incorrectly. | [`DeleteInstrumentIdentifierException2Exception`](../../doc/models/delete-instrument-identifier-exception-2-exception.md) |
| 409 | Conflict. The token is linked to a Payment Instrument. | [`DeleteInstrumentIdentifierException3Exception`](../../doc/models/delete-instrument-identifier-exception-3-exception.md) |
| 410 | Token Not Available. The token has been deleted. | [`DeleteInstrumentIdentifierException4Exception`](../../doc/models/delete-instrument-identifier-exception-4-exception.md) |
| 424 | Failed Dependency: e.g. The profile represented by the profile-id may not exist or the profile-id was entered incorrectly. | [`DeleteInstrumentIdentifierException5Exception`](../../doc/models/delete-instrument-identifier-exception-5-exception.md) |
| 500 | Unexpected error. | [`DeleteInstrumentIdentifierException6Exception`](../../doc/models/delete-instrument-identifier-exception-6-exception.md) |


# Get Instrument Identifier Payment Instruments List

|  |  |  |
| --- | --- | --- |
|**Instrument Identifiers**<br>An Instrument Identifier represents either a card number, or in the case of an ACH bank account, the routing <br>and account numbers.<br>The same token Id is returned for a specific card number or bank account & routing number allowing the <br>Instrument Identifier Id to be used for cross-channel payment tracking.<br>An Instrument Identifier can exist independently but also be associated with a [Customer Payment Instrument](#token-management_customer-payment-instrument_create-a-customer-payment-instrument) <br>or [Standalone Payment Instrument](#token-management_payment-instrument_create-a-payment-instrument).|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|**Retrieving all Payment Instruments associated with an Instrument Identifier**<br>Your system can use this API to retrieve all Payment Instruments linked to an Instrument Identifier.

```csharp
GetInstrumentIdentifierPaymentInstrumentsListAsync(
    string instrumentIdentifierId,
    string profileId = null,
    bool? retrieveBinDetails = null,
    long? offset = 0L,
    long? limit = 20L)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `instrumentIdentifierId` | `string` | Template, Required | The Id of an Instrument Identifier.<br><br>**Constraints**: *Minimum Length*: `12`, *Maximum Length*: `32` |
| `profileId` | `string` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |
| `retrieveBinDetails` | `bool?` | Query, Optional | Retrieve the Bin Details of PAN or network token |
| `offset` | `long?` | Query, Optional | Starting record in zero-based dataset that should be returned as the first object in the array. Default is 0.<br><br>**Default**: `0L`<br><br>**Constraints**: `>= 0` |
| `limit` | `long?` | Query, Optional | The maximum number that can be returned in the array starting from the offset record in zero-based dataset. Default is 20, maximum is 100.<br><br>**Default**: `20L`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

**200**: Returns all existing Payment Instruments associated with the supplied Id.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PaymentInstrumentList](../../doc/models/payment-instrument-list.md).

## Example Usage

```csharp
string instrumentIdentifierId = "instrumentIdentifierId0";
long? offset = 0L;
long? limit = 20L;
try
{
    ApiResponse<PaymentInstrumentList> result = await instrumentIdentifierController.GetInstrumentIdentifierPaymentInstrumentsListAsync(
        instrumentIdentifierId,
        null,
        null,
        offset,
        limit
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetInstrumentIdentifierPaymentInstrumentsListException)
    {
       // TODO: Handle GetInstrumentIdentifierPaymentInstrumentsListException exception here
    }
    if (e is GetInstrumentIdentifierPaymentInstrumentsListException2Exception)
    {
       // TODO: Handle GetInstrumentIdentifierPaymentInstrumentsListException2Exception exception here
    }
    if (e is GetInstrumentIdentifierPaymentInstrumentsListException3Exception)
    {
       // TODO: Handle GetInstrumentIdentifierPaymentInstrumentsListException3Exception exception here
    }
    if (e is GetInstrumentIdentifierPaymentInstrumentsListException4Exception)
    {
       // TODO: Handle GetInstrumentIdentifierPaymentInstrumentsListException4Exception exception here
    }
    if (e is GetInstrumentIdentifierPaymentInstrumentsListException5Exception)
    {
       // TODO: Handle GetInstrumentIdentifierPaymentInstrumentsListException5Exception exception here
    }
    if (e is GetInstrumentIdentifierPaymentInstrumentsListException6Exception)
    {
       // TODO: Handle GetInstrumentIdentifierPaymentInstrumentsListException6Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | [`GetInstrumentIdentifierPaymentInstrumentsListException`](../../doc/models/get-instrument-identifier-payment-instruments-list-exception.md) |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`GetInstrumentIdentifierPaymentInstrumentsListException2Exception`](../../doc/models/get-instrument-identifier-payment-instruments-list-exception-2-exception.md) |
| 404 | Token Not Found. The Id may not exist or was entered incorrectly. | [`GetInstrumentIdentifierPaymentInstrumentsListException3Exception`](../../doc/models/get-instrument-identifier-payment-instruments-list-exception-3-exception.md) |
| 410 | Token Not Available. The token has been deleted. | [`GetInstrumentIdentifierPaymentInstrumentsListException4Exception`](../../doc/models/get-instrument-identifier-payment-instruments-list-exception-4-exception.md) |
| 424 | Failed Dependency: e.g. The profile represented by the profile-id may not exist or the profile-id was entered incorrectly. | [`GetInstrumentIdentifierPaymentInstrumentsListException5Exception`](../../doc/models/get-instrument-identifier-payment-instruments-list-exception-5-exception.md) |
| 500 | Unexpected error. | [`GetInstrumentIdentifierPaymentInstrumentsListException6Exception`](../../doc/models/get-instrument-identifier-payment-instruments-list-exception-6-exception.md) |


# Post Instrument Identifier Enrollment

|  |  |  |
| --- | --- | --- |
|**Instrument Identifiers**<br>An Instrument Identifier represents either a card number, or in the case of an ACH bank account, the routing and account number.<br>The same token Id is returned for a specific card number or bank account & routing number allowing the Instrument Identifier Id to be used for cross-channel payment tracking.<br>An Instrument Identifier can exist independently but also be associated with a [Customer Payment Instrument](#token-management_customer-payment-instrument_create-a-customer-payment-instrument) or [Standalone Payment Instrument](#token-management_payment-instrument_create-a-payment-instrument).|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|**Enroll an Instrument Identifier for a Payment Network Token**<br>Your system can use this API to provision a Network token for an existing Instrument Identifier.<br>Network tokens perform better than regular card numbers and they are not necessarily invalidated when a cardholder loses their card, or it expires.<br>A Network token can be [provisioned when creating an Instrument Identifier](#token-management_instrument-identifier_create-an-instrument-identifier_samplerequests-dropdown_create-instrument-identifier-card-enroll-for-network-token_liveconsole-tab-request-body).This will occur automatically when creating a [Customer](#payments_payments_process-a-payment_samplerequests-dropdown_authorization-with-token-create_authorization-with-customer-token-creation_liveconsole-tab-request-body), [Payment Instrument](#payments_payments_process-a-payment_samplerequests-dropdown_authorization-with-token-create_authorization-create-default-payment-instrument-shipping-address-for-existing-customer_liveconsole-tab-request-body) or [Instrument Identifier](#payments_payments_process-a-payment_samplerequests-dropdown_authorization-with-token-create_authorization-with-instrument-identifier-token-creation_liveconsole-tab-request-body) via the Payments API.<br>For more information about Payment Network Tokens see the Developer Guide.

```csharp
PostInstrumentIdentifierEnrollmentAsync(
    string instrumentIdentifierId,
    Models.PostInstrumentIdentifierEnrollmentRequest postInstrumentIdentifierEnrollmentRequest,
    string profileId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `instrumentIdentifierId` | `string` | Template, Required | The Id of an Instrument Identifier.<br><br>**Constraints**: *Minimum Length*: `12`, *Maximum Length*: `32` |
| `postInstrumentIdentifierEnrollmentRequest` | [`PostInstrumentIdentifierEnrollmentRequest`](../../doc/models/post-instrument-identifier-enrollment-request.md) | Body, Required | Specify Enrollable Card details |
| `profileId` | `string` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |

## Response Type

**204**: The request is fulfilled but does not need to return a body

`Task`

## Example Usage

```csharp
string instrumentIdentifierId = "instrumentIdentifierId0";
PostInstrumentIdentifierEnrollmentRequest postInstrumentIdentifierEnrollmentRequest = new PostInstrumentIdentifierEnrollmentRequest
{
};

try
{
    await instrumentIdentifierController.PostInstrumentIdentifierEnrollmentAsync(
        instrumentIdentifierId,
        postInstrumentIdentifierEnrollmentRequest
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PostInstrumentIdentifierEnrollmentException)
    {
       // TODO: Handle PostInstrumentIdentifierEnrollmentException exception here
    }
    if (e is PostInstrumentIdentifierEnrollmentException2Exception)
    {
       // TODO: Handle PostInstrumentIdentifierEnrollmentException2Exception exception here
    }
    if (e is PostInstrumentIdentifierEnrollmentException3Exception)
    {
       // TODO: Handle PostInstrumentIdentifierEnrollmentException3Exception exception here
    }
    if (e is PostInstrumentIdentifierEnrollmentException4Exception)
    {
       // TODO: Handle PostInstrumentIdentifierEnrollmentException4Exception exception here
    }
    if (e is PostInstrumentIdentifierEnrollmentException5Exception)
    {
       // TODO: Handle PostInstrumentIdentifierEnrollmentException5Exception exception here
    }
    if (e is PostInstrumentIdentifierEnrollmentException6Exception)
    {
       // TODO: Handle PostInstrumentIdentifierEnrollmentException6Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | [`PostInstrumentIdentifierEnrollmentException`](../../doc/models/post-instrument-identifier-enrollment-exception.md) |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`PostInstrumentIdentifierEnrollmentException2Exception`](../../doc/models/post-instrument-identifier-enrollment-exception-2-exception.md) |
| 404 | Token Not Found. The Id may not exist or was entered incorrectly. | [`PostInstrumentIdentifierEnrollmentException3Exception`](../../doc/models/post-instrument-identifier-enrollment-exception-3-exception.md) |
| 410 | Token Not Available. The token has been deleted. | [`PostInstrumentIdentifierEnrollmentException4Exception`](../../doc/models/post-instrument-identifier-enrollment-exception-4-exception.md) |
| 424 | Failed Dependency: e.g. The profile represented by the profile-id may not exist or the profile-id was entered incorrectly. | [`PostInstrumentIdentifierEnrollmentException5Exception`](../../doc/models/post-instrument-identifier-enrollment-exception-5-exception.md) |
| 500 | Unexpected error. | [`PostInstrumentIdentifierEnrollmentException6Exception`](../../doc/models/post-instrument-identifier-enrollment-exception-6-exception.md) |

