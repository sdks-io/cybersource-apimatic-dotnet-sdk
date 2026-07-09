# Customer Payment Instrument

```csharp
CustomerPaymentInstrumentController customerPaymentInstrumentController = client.CustomerPaymentInstrumentController;
```

## Class Name

`CustomerPaymentInstrumentController`

## Methods

* [Post Customer Payment Instrument](../../doc/controllers/customer-payment-instrument.md#post-customer-payment-instrument)
* [Get Customer Payment Instruments List](../../doc/controllers/customer-payment-instrument.md#get-customer-payment-instruments-list)
* [Get Customer Payment Instrument](../../doc/controllers/customer-payment-instrument.md#get-customer-payment-instrument)
* [Patch Customers Payment Instrument](../../doc/controllers/customer-payment-instrument.md#patch-customers-payment-instrument)
* [Delete Customer Payment Instrument](../../doc/controllers/customer-payment-instrument.md#delete-customer-payment-instrument)


# Post Customer Payment Instrument

|  |  |  |
| --- | --- | --- |
|**Customer Payment Instrument**<br>A Customer Payment Instrument represents tokenized customer payment information such as expiration date, billing address & card type.<br>A [Customer](#token-management_customer_create-a-customer) can have [one or more Payment Instruments](#token-management_customer-payment-instrument_retrieve-a-customer-payment-instrument), with one allocated as the Customers default for use in payments.<br>A Payment Instrument token does not store the card number. A Payment Instrument is associated with an [Instrument Identifier](#token-management_instrument-identifier_create-an-instrument-identifier) that represents either a payment card number, or in the case of an ACH bank account, the routing and account number.<br><br>**Creating a Customer Payment Instrument**<br>It is recommended you [create a Customer Payment Instrument via a Payment Authorization](#payments_payments_process-a-payment_samplerequests-dropdown_authorization-with-token-create_authorization-create-default-payment-instrument-shipping-address-for-existing-customer_liveconsole-tab-request-body), this can be for a zero amount.<br>In Europe: You should perform Payer Authentication alongside the Authorization.|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|**Payment Network Tokens**<br>Network tokens perform better than regular card numbers and they are not necessarily invalidated when a cardholder loses their card, or it expires.<br>A Payment Network Token will be automatically created and used in future payments if you are enabled for the service.<br>A Payment Network Token can also be [provisioned for an existing Instrument Identifier](#token-management_instrument-identifier_enroll-an-instrument-identifier-for-payment-network-token).<br>For more information about Payment Network Tokens see the Developer Guide.<br><br>**Payments with Customers Payment Instrument**<br>To perform a payment with a particular Payment Instrument or Shipping Address specify the [Payment Instrument in the payment request](#payments_payments_process-a-payment_samplerequests-dropdown_authorization-using-tokens_authorization-with-customer-payment-instrument-and-shipping-address-token-id_liveconsole-tab-request-body).

```csharp
PostCustomerPaymentInstrumentAsync(
    string customerId,
    Models.PostCustomerPaymentInstrumentRequest postCustomerPaymentInstrumentRequest,
    string profileId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `customerId` | `string` | Template, Required | The Id of a Customer.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `postCustomerPaymentInstrumentRequest` | [`PostCustomerPaymentInstrumentRequest`](../../doc/models/post-customer-payment-instrument-request.md) | Body, Required | - |
| `profileId` | `string` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |

## Response Type

**201**: A new Payment Instrument has been created.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PaymentInstrument11](../../doc/models/payment-instrument-11.md).

## Example Usage

```csharp
string customerId = "customerId6";
PostCustomerPaymentInstrumentRequest postCustomerPaymentInstrumentRequest = new PostCustomerPaymentInstrumentRequest
{
};

try
{
    ApiResponse<PaymentInstrument11> result = await customerPaymentInstrumentController.PostCustomerPaymentInstrumentAsync(
        customerId,
        postCustomerPaymentInstrumentRequest
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PostCustomerPaymentInstrumentException)
    {
       // TODO: Handle PostCustomerPaymentInstrumentException exception here
    }
    if (e is PostCustomerPaymentInstrumentException2Exception)
    {
       // TODO: Handle PostCustomerPaymentInstrumentException2Exception exception here
    }
    if (e is PostCustomerPaymentInstrumentException3Exception)
    {
       // TODO: Handle PostCustomerPaymentInstrumentException3Exception exception here
    }
    if (e is PostCustomerPaymentInstrumentException4Exception)
    {
       // TODO: Handle PostCustomerPaymentInstrumentException4Exception exception here
    }
    if (e is PostCustomerPaymentInstrumentException5Exception)
    {
       // TODO: Handle PostCustomerPaymentInstrumentException5Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | [`PostCustomerPaymentInstrumentException`](../../doc/models/post-customer-payment-instrument-exception.md) |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`PostCustomerPaymentInstrumentException2Exception`](../../doc/models/post-customer-payment-instrument-exception-2-exception.md) |
| 409 | Conflict. The token is linked to a Payment Instrument. | [`PostCustomerPaymentInstrumentException3Exception`](../../doc/models/post-customer-payment-instrument-exception-3-exception.md) |
| 424 | Failed Dependency: e.g. The profile represented by the profile-id may not exist or the profile-id was entered incorrectly. | [`PostCustomerPaymentInstrumentException4Exception`](../../doc/models/post-customer-payment-instrument-exception-4-exception.md) |
| 500 | Unexpected error. | [`PostCustomerPaymentInstrumentException5Exception`](../../doc/models/post-customer-payment-instrument-exception-5-exception.md) |


# Get Customer Payment Instruments List

|  |  |  |
| --- | --- | --- |
|**Customer Payment Instrument**<br>A Customer Payment Instrument represents tokenized customer payment information such as expiration date, billing address & card type.<br>A [Customer](#token-management_customer_create-a-customer) can have [one or more Payment Instruments](#token-management_customer-payment-instrument_retrieve-a-customer-payment-instrument), with one allocated as the Customers default for use in payments.<br>A Payment Instrument token does not store the card number. A Payment Instrument is associated with an [Instrument Identifier](#token-management_instrument-identifier_create-an-instrument-identifier) that represents either a payment card number, or in the case of an ACH bank account, the routing and account number.<br>|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|**Retrieving all Customer Payment Instruments**<br>Your system can use this API to retrieve all existing Payment Instruments for a Customer.

```csharp
GetCustomerPaymentInstrumentsListAsync(
    string customerId,
    string profileId = null,
    long? offset = 0L,
    long? limit = 20L)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `customerId` | `string` | Template, Required | The Id of a Customer.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `profileId` | `string` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |
| `offset` | `long?` | Query, Optional | Starting record in zero-based dataset that should be returned as the first object in the array. Default is 0.<br><br>**Default**: `0L`<br><br>**Constraints**: `>= 0` |
| `limit` | `long?` | Query, Optional | The maximum number that can be returned in the array starting from the offset record in zero-based dataset. Default is 20, maximum is 100.<br><br>**Default**: `20L`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

**200**: Returns all existing Payment Instruments associated with the supplied Id.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PaymentInstrumentList](../../doc/models/payment-instrument-list.md).

## Example Usage

```csharp
string customerId = "customerId6";
long? offset = 0L;
long? limit = 20L;
try
{
    ApiResponse<PaymentInstrumentList> result = await customerPaymentInstrumentController.GetCustomerPaymentInstrumentsListAsync(
        customerId,
        null,
        offset,
        limit
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetCustomerPaymentInstrumentsListException)
    {
       // TODO: Handle GetCustomerPaymentInstrumentsListException exception here
    }
    if (e is GetCustomerPaymentInstrumentsListException2Exception)
    {
       // TODO: Handle GetCustomerPaymentInstrumentsListException2Exception exception here
    }
    if (e is GetCustomerPaymentInstrumentsListException3Exception)
    {
       // TODO: Handle GetCustomerPaymentInstrumentsListException3Exception exception here
    }
    if (e is GetCustomerPaymentInstrumentsListException4Exception)
    {
       // TODO: Handle GetCustomerPaymentInstrumentsListException4Exception exception here
    }
    if (e is GetCustomerPaymentInstrumentsListException5Exception)
    {
       // TODO: Handle GetCustomerPaymentInstrumentsListException5Exception exception here
    }
    if (e is GetCustomerPaymentInstrumentsListException6Exception)
    {
       // TODO: Handle GetCustomerPaymentInstrumentsListException6Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | [`GetCustomerPaymentInstrumentsListException`](../../doc/models/get-customer-payment-instruments-list-exception.md) |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`GetCustomerPaymentInstrumentsListException2Exception`](../../doc/models/get-customer-payment-instruments-list-exception-2-exception.md) |
| 404 | Token Not Found. The Id may not exist or was entered incorrectly. | [`GetCustomerPaymentInstrumentsListException3Exception`](../../doc/models/get-customer-payment-instruments-list-exception-3-exception.md) |
| 410 | Token Not Available. The token has been deleted. | [`GetCustomerPaymentInstrumentsListException4Exception`](../../doc/models/get-customer-payment-instruments-list-exception-4-exception.md) |
| 424 | Failed Dependency: e.g. The profile represented by the profile-id may not exist or the profile-id was entered incorrectly. | [`GetCustomerPaymentInstrumentsListException5Exception`](../../doc/models/get-customer-payment-instruments-list-exception-5-exception.md) |
| 500 | Unexpected error. | [`GetCustomerPaymentInstrumentsListException6Exception`](../../doc/models/get-customer-payment-instruments-list-exception-6-exception.md) |


# Get Customer Payment Instrument

|  |  |  |
| --- | --- | --- |
|**Customer Payment Instrument**<br>A Customer Payment Instrument represents tokenized customer payment information such as expiration date, billing address & card type.<br>A [Customer](#token-management_customer_create-a-customer) can have [one or more Payment Instruments](#token-management_customer-payment-instrument_retrieve-a-customer-payment-instrument), with one allocated as the Customers default for use in payments.<br>A Payment Instrument token does not store the card number. A Payment Instrument is associated with an [Instrument Identifier](#token-management_instrument-identifier_create-an-instrument-identifier) that represents either a payment card number, or in the case of an ACH bank account, the routing and account number.<br>|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|**Retrieving a Customer Payment Instrument**<br>Your system can use this API to retrieve an existing Payment Instrument for a Customer.<br>To perform a payment with a particular Payment Instrument simply specify the [Payment Instrument Id in the payments request](#payments_payments_process-a-payment_samplerequests-dropdown_authorization-using-tokens_authorization-with-customer-payment-instrument-and-shipping-address-token-id_liveconsole-tab-request-body).

```csharp
GetCustomerPaymentInstrumentAsync(
    string customerId,
    string paymentInstrumentId,
    string profileId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `customerId` | `string` | Template, Required | The Id of a Customer.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `paymentInstrumentId` | `string` | Template, Required | The Id of a payment instrument.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `profileId` | `string` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |

## Response Type

**200**: Returns an existing Payment Instrument associated with the supplied Id.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PaymentInstrument11](../../doc/models/payment-instrument-11.md).

## Example Usage

```csharp
string customerId = "customerId6";
string paymentInstrumentId = "paymentInstrumentId2";
try
{
    ApiResponse<PaymentInstrument11> result = await customerPaymentInstrumentController.GetCustomerPaymentInstrumentAsync(
        customerId,
        paymentInstrumentId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetCustomerPaymentInstrumentException)
    {
       // TODO: Handle GetCustomerPaymentInstrumentException exception here
    }
    if (e is GetCustomerPaymentInstrumentException2Exception)
    {
       // TODO: Handle GetCustomerPaymentInstrumentException2Exception exception here
    }
    if (e is GetCustomerPaymentInstrumentException3Exception)
    {
       // TODO: Handle GetCustomerPaymentInstrumentException3Exception exception here
    }
    if (e is GetCustomerPaymentInstrumentException4Exception)
    {
       // TODO: Handle GetCustomerPaymentInstrumentException4Exception exception here
    }
    if (e is GetCustomerPaymentInstrumentException5Exception)
    {
       // TODO: Handle GetCustomerPaymentInstrumentException5Exception exception here
    }
    if (e is GetCustomerPaymentInstrumentException6Exception)
    {
       // TODO: Handle GetCustomerPaymentInstrumentException6Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | [`GetCustomerPaymentInstrumentException`](../../doc/models/get-customer-payment-instrument-exception.md) |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`GetCustomerPaymentInstrumentException2Exception`](../../doc/models/get-customer-payment-instrument-exception-2-exception.md) |
| 404 | Token Not Found. The Id may not exist or was entered incorrectly. | [`GetCustomerPaymentInstrumentException3Exception`](../../doc/models/get-customer-payment-instrument-exception-3-exception.md) |
| 410 | Token Not Available. The token has been deleted. | [`GetCustomerPaymentInstrumentException4Exception`](../../doc/models/get-customer-payment-instrument-exception-4-exception.md) |
| 424 | Failed Dependency: e.g. The profile represented by the profile-id may not exist or the profile-id was entered incorrectly. | [`GetCustomerPaymentInstrumentException5Exception`](../../doc/models/get-customer-payment-instrument-exception-5-exception.md) |
| 500 | Unexpected error. | [`GetCustomerPaymentInstrumentException6Exception`](../../doc/models/get-customer-payment-instrument-exception-6-exception.md) |


# Patch Customers Payment Instrument

|  |  |  |
| --- | --- | --- |
|**Customer Payment Instrument**<br>A Customer Payment Instrument represents tokenized customer payment information such as expiration date, billing address & card type.<br>A [Customer](#token-management_customer_create-a-customer) can have [one or more Payment Instruments](#token-management_customer-payment-instrument_retrieve-a-customer-payment-instrument), with one allocated as the Customers default for use in payments.<br>A Payment Instrument token does not store the card number. A Payment Instrument is associated with an [Instrument Identifier](#token-management_instrument-identifier_create-an-instrument-identifier) that represents either a payment card number, or in the case of an ACH bank account, the routing and account number.<br>|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|**Updating a Customers Payment Instrument**<br>Your system can use this API to update an existing Payment Instrument for a Customer, including selecting a [default Payment Instrument](#token-management_customer-payment-instrument_update-a-customer-payment-instrument_samplerequests-dropdown_make-customer-payment-instrument-the-default_liveconsole-tab-request-body) for use in payments.

```csharp
PatchCustomersPaymentInstrumentAsync(
    string customerId,
    string paymentInstrumentId,
    Models.PatchCustomerPaymentInstrumentRequest patchCustomerPaymentInstrumentRequest,
    string profileId = null,
    string ifMatch = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `customerId` | `string` | Template, Required | The Id of a Customer.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `paymentInstrumentId` | `string` | Template, Required | The Id of a payment instrument.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `patchCustomerPaymentInstrumentRequest` | [`PatchCustomerPaymentInstrumentRequest`](../../doc/models/patch-customer-payment-instrument-request.md) | Body, Required | - |
| `profileId` | `string` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |
| `ifMatch` | `string` | Header, Optional | Contains an ETag value from a GET request to make the request conditional.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |

## Response Type

**200**: Returns an existing Payment Instrument associated with the supplied Id.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PaymentInstrument11](../../doc/models/payment-instrument-11.md).

## Example Usage

```csharp
string customerId = "customerId6";
string paymentInstrumentId = "paymentInstrumentId2";
PatchCustomerPaymentInstrumentRequest patchCustomerPaymentInstrumentRequest = new PatchCustomerPaymentInstrumentRequest
{
};

try
{
    ApiResponse<PaymentInstrument11> result = await customerPaymentInstrumentController.PatchCustomersPaymentInstrumentAsync(
        customerId,
        paymentInstrumentId,
        patchCustomerPaymentInstrumentRequest
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PatchCustomersPaymentInstrumentException)
    {
       // TODO: Handle PatchCustomersPaymentInstrumentException exception here
    }
    if (e is PatchCustomersPaymentInstrumentException2Exception)
    {
       // TODO: Handle PatchCustomersPaymentInstrumentException2Exception exception here
    }
    if (e is PatchCustomersPaymentInstrumentException3Exception)
    {
       // TODO: Handle PatchCustomersPaymentInstrumentException3Exception exception here
    }
    if (e is PatchCustomersPaymentInstrumentException4Exception)
    {
       // TODO: Handle PatchCustomersPaymentInstrumentException4Exception exception here
    }
    if (e is PatchCustomersPaymentInstrumentException5Exception)
    {
       // TODO: Handle PatchCustomersPaymentInstrumentException5Exception exception here
    }
    if (e is PatchCustomersPaymentInstrumentException6Exception)
    {
       // TODO: Handle PatchCustomersPaymentInstrumentException6Exception exception here
    }
    if (e is PatchCustomersPaymentInstrumentException7Exception)
    {
       // TODO: Handle PatchCustomersPaymentInstrumentException7Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | [`PatchCustomersPaymentInstrumentException`](../../doc/models/patch-customers-payment-instrument-exception.md) |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`PatchCustomersPaymentInstrumentException2Exception`](../../doc/models/patch-customers-payment-instrument-exception-2-exception.md) |
| 404 | Token Not Found. The Id may not exist or was entered incorrectly. | [`PatchCustomersPaymentInstrumentException3Exception`](../../doc/models/patch-customers-payment-instrument-exception-3-exception.md) |
| 410 | Token Not Available. The token has been deleted. | [`PatchCustomersPaymentInstrumentException4Exception`](../../doc/models/patch-customers-payment-instrument-exception-4-exception.md) |
| 412 | Precondition Failed: The If-Match request header value does not match the current resources ETag | [`PatchCustomersPaymentInstrumentException5Exception`](../../doc/models/patch-customers-payment-instrument-exception-5-exception.md) |
| 424 | Failed Dependency: e.g. The profile represented by the profile-id may not exist or the profile-id was entered incorrectly. | [`PatchCustomersPaymentInstrumentException6Exception`](../../doc/models/patch-customers-payment-instrument-exception-6-exception.md) |
| 500 | Unexpected error. | [`PatchCustomersPaymentInstrumentException7Exception`](../../doc/models/patch-customers-payment-instrument-exception-7-exception.md) |


# Delete Customer Payment Instrument

|  |  |  |
| --- | --- | --- |
|**Customer Payment Instrument**<br>A Customer Payment Instrument represents tokenized customer payment information such as expiration date, billing address & card type.<br>A [Customer](#token-management_customer_create-a-customer) can have [one or more Payment Instruments](#token-management_customer-payment-instrument_retrieve-a-customer-payment-instrument), with one allocated as the Customers default for use in payments.<br>A Payment Instrument token does not store the card number. A Payment Instrument is associated with an [Instrument Identifier](#token-management_instrument-identifier_create-an-instrument-identifier) that represents either a payment card number, or in the case of an ACH bank account, the routing and account number.<br>|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|**Deleting a Customers Payment Instrument**<br>Your system can use this API to delete an existing Payment Instrument for a Customer.<br>Any Instrument Identifiers representing the card number will also be deleted if they are not associated with any other Payment Instruments.<br>If a customer has more than one Payment Instrument then the default Payment Instrument cannot be deleted without first selecting a [new default Payment Instrument](#token-management_customer-payment-instrument_update-a-customer-payment-instrument_samplerequests-dropdown_make-customer-payment-instrument-the-default_liveconsole-tab-request-body).

```csharp
DeleteCustomerPaymentInstrumentAsync(
    string customerId,
    string paymentInstrumentId,
    string profileId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `customerId` | `string` | Template, Required | The Id of a Customer.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `paymentInstrumentId` | `string` | Template, Required | The Id of a payment instrument.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `profileId` | `string` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |

## Response Type

**204**: The request is fulfilled but does not need to return a body

`Task`

## Example Usage

```csharp
string customerId = "customerId6";
string paymentInstrumentId = "paymentInstrumentId2";
try
{
    await customerPaymentInstrumentController.DeleteCustomerPaymentInstrumentAsync(
        customerId,
        paymentInstrumentId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is DeleteCustomerPaymentInstrumentException)
    {
       // TODO: Handle DeleteCustomerPaymentInstrumentException exception here
    }
    if (e is DeleteCustomerPaymentInstrumentException2Exception)
    {
       // TODO: Handle DeleteCustomerPaymentInstrumentException2Exception exception here
    }
    if (e is DeleteCustomerPaymentInstrumentException3Exception)
    {
       // TODO: Handle DeleteCustomerPaymentInstrumentException3Exception exception here
    }
    if (e is DeleteCustomerPaymentInstrumentException4Exception)
    {
       // TODO: Handle DeleteCustomerPaymentInstrumentException4Exception exception here
    }
    if (e is DeleteCustomerPaymentInstrumentException5Exception)
    {
       // TODO: Handle DeleteCustomerPaymentInstrumentException5Exception exception here
    }
    if (e is DeleteCustomerPaymentInstrumentException6Exception)
    {
       // TODO: Handle DeleteCustomerPaymentInstrumentException6Exception exception here
    }
    if (e is DeleteCustomerPaymentInstrumentException7Exception)
    {
       // TODO: Handle DeleteCustomerPaymentInstrumentException7Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | [`DeleteCustomerPaymentInstrumentException`](../../doc/models/delete-customer-payment-instrument-exception.md) |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`DeleteCustomerPaymentInstrumentException2Exception`](../../doc/models/delete-customer-payment-instrument-exception-2-exception.md) |
| 404 | Token Not Found. The Id may not exist or was entered incorrectly. | [`DeleteCustomerPaymentInstrumentException3Exception`](../../doc/models/delete-customer-payment-instrument-exception-3-exception.md) |
| 409 | Conflict. The token is linked to a Payment Instrument. | [`DeleteCustomerPaymentInstrumentException4Exception`](../../doc/models/delete-customer-payment-instrument-exception-4-exception.md) |
| 410 | Token Not Available. The token has been deleted. | [`DeleteCustomerPaymentInstrumentException5Exception`](../../doc/models/delete-customer-payment-instrument-exception-5-exception.md) |
| 424 | Failed Dependency: e.g. The profile represented by the profile-id may not exist or the profile-id was entered incorrectly. | [`DeleteCustomerPaymentInstrumentException6Exception`](../../doc/models/delete-customer-payment-instrument-exception-6-exception.md) |
| 500 | Unexpected error. | [`DeleteCustomerPaymentInstrumentException7Exception`](../../doc/models/delete-customer-payment-instrument-exception-7-exception.md) |

