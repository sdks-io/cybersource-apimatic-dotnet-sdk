# Customer

A Customer can be linked to multiple Payment Instruments and Shipping Addresses.
With one Payment Instrument and Shipping Address designated as the default.
It stores merchant reference information for the Customer such as email and merchant defined data.

```csharp
CustomerController customerController = client.CustomerController;
```

## Class Name

`CustomerController`

## Methods

* [Post Customer](../../doc/controllers/customer.md#post-customer)
* [Get Customer](../../doc/controllers/customer.md#get-customer)
* [Patch Customer](../../doc/controllers/customer.md#patch-customer)
* [Delete Customer](../../doc/controllers/customer.md#delete-customer)


# Post Customer

|  |  |  |
| --- | --- | --- |
|**Customers**<br>A Customer represents your tokenized customer information.<br>You should associate the Customer Id with the customer account on your systems.<br>A Customer can have one or more [Payment Instruments](#token-management_customer-payment-instrument_create-a-customer-payment-instrumentl) or [Shipping Addresses](#token-management_customer-shipping-address_create-a-customer-shipping-address) with one allocated as the Customers default.<br><br>**Creating a Customer**<br>It is recommended you [create a Customer via a Payment Authorization](#payments_payments_process-a-payment_samplerequests-dropdown_authorization-with-token-create_authorization-with-customer-token-creation_liveconsole-tab-request-body), this can be for a zero amount.<br>The Customer will be created with a Payment Instrument and Shipping Address.<br>You can also [add additional Payment Instruments to a Customer via a Payment Authorization](#payments_payments_process-a-payment_samplerequests-dropdown_authorization-with-token-create_authorization-create-default-payment-instrument-shipping-address-for-existing-customer_liveconsole-tab-request-body).<br>In Europe: You should perform Payer Authentication alongside the Authorization.|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|**Payment Network Tokens**<br>Network tokens perform better than regular card numbers and they are not necessarily invalidated when a cardholder loses their card, or it expires.<br>A Payment Network Token will be automatically created and used in future payments if you are enabled for the service.<br>A Payment Network Token can also be [provisioned for an existing Instrument Identifier](#token-management_instrument-identifier_enroll-an-instrument-identifier-for-payment-network-token).<br>For more information about Payment Network Tokens see the Developer Guide.<br><br>**Payments with Customers**<br>To perform a payment with the Customers default details specify the [Customer Id in the payments request](#payments_payments_process-a-payment_samplerequests-dropdown_authorization-using-tokens_authorization-with-customer-token-id_liveconsole-tab-request-body).<br>To perform a payment with a particular Payment Instrument or Shipping Address <br>specify the [Payment Instrument or Shipping Address Ids in the payments request](#payments_payments_process-a-payment_samplerequests-dropdown_authorization-using-tokens_authorization-with-customer-payment-instrument-and-shipping-address-token-id_liveconsole-tab-request-body).
The availability of API features for a merchant may depend on the portfolio configuration and may need to be enabled at the portfolio level before they can be added to merchant accounts.

```csharp
PostCustomerAsync(
    Models.PostCustomerRequest postCustomerRequest,
    string profileId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `postCustomerRequest` | [`PostCustomerRequest`](../../doc/models/post-customer-request.md) | Body, Required | - |
| `profileId` | `string` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |

## Response Type

**201**: A new Customer has been created.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TmsV2CustomersResponse](../../doc/models/tms-v2-customers-response.md).

## Example Usage

```csharp
PostCustomerRequest postCustomerRequest = new PostCustomerRequest
{
};

try
{
    ApiResponse<TmsV2CustomersResponse> result = await customerController.PostCustomerAsync(postCustomerRequest);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PostCustomerException)
    {
       // TODO: Handle PostCustomerException exception here
    }
    if (e is PostCustomerException2Exception)
    {
       // TODO: Handle PostCustomerException2Exception exception here
    }
    if (e is PostCustomerException3Exception)
    {
       // TODO: Handle PostCustomerException3Exception exception here
    }
    if (e is PostCustomerException4Exception)
    {
       // TODO: Handle PostCustomerException4Exception exception here
    }
    if (e is PostCustomerException5Exception)
    {
       // TODO: Handle PostCustomerException5Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | [`PostCustomerException`](../../doc/models/post-customer-exception.md) |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`PostCustomerException2Exception`](../../doc/models/post-customer-exception-2-exception.md) |
| 409 | Conflict. The token is linked to a Payment Instrument. | [`PostCustomerException3Exception`](../../doc/models/post-customer-exception-3-exception.md) |
| 424 | Failed Dependency: e.g. The profile represented by the profile-id may not exist or the profile-id was entered incorrectly. | [`PostCustomerException4Exception`](../../doc/models/post-customer-exception-4-exception.md) |
| 500 | Unexpected error. | [`PostCustomerException5Exception`](../../doc/models/post-customer-exception-5-exception.md) |


# Get Customer

|  |  |  |
| --- | --- | --- |
|**Customers**<br>A Customer represents your tokenized customer information.<br>You should associate the Customer Id with the customer account on your systems.<br>A Customer can have one or more [Payment Instruments](#token-management_customer-payment-instrument_create-a-customer-payment-instrumentl) or [Shipping Addresses](#token-management_customer-shipping-address_create-a-customer-shipping-address) with one allocated as the Customers default.<br><br>**Retrieving a Customer**<br>When your customer signs into their account, your system can use this API to retrieve the Customers default Payment Instrument and Shipping Address.<br>**Note: the actual card data will be masked.**<br>If your customer wants to see other available Payment Instruments, your system can [retrieve all Payment Instruments](#token-management_customer-payment-instrument_list-payment-instruments-for-a-customer) associated with the Customer.<br>The same applies to [Shipping Addresses](#token-management_customer-shipping-address_list-shipping-addresses-for-a-customer).|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|**Payment Network Tokens**<br>Network tokens perform better than regular card numbers and they are not necessarily invalidated when a cardholder loses their card, or it expires.<br>A Payment Network Token will be automatically created and used in future payments if you are enabled for the service.<br>A Payment Network Token can also be [provisioned for an existing Instrument Identifier](#token-management_instrument-identifier_enroll-an-instrument-identifier-for-payment-network-token).<br>For more information about Payment Network Tokens see the Developer Guide.<br><br>**Payments with Customers**<br>To perform a payment with the Customers default details specify the [Customer Id in the payments request](#payments_payments_process-a-payment_samplerequests-dropdown_authorization-using-tokens_authorization-with-customer-token-id_liveconsole-tab-request-body).<br>To perform a payment with a particular Payment Instrument or Shipping Address <br>specify the [Payment Instrument or Shipping Address Ids in the payments request](#payments_payments_process-a-payment_samplerequests-dropdown_authorization-using-tokens_authorization-with-customer-payment-instrument-and-shipping-address-token-id_liveconsole-tab-request-body).

```csharp
GetCustomerAsync(
    string customerId,
    string profileId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `customerId` | `string` | Template, Required | The Id of a Customer.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `profileId` | `string` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |

## Response Type

**200**: Returns an existing Customer associated with the supplied Id.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetCustomerResponse](../../doc/models/get-customer-response.md).

## Example Usage

```csharp
string customerId = "customerId6";
try
{
    ApiResponse<GetCustomerResponse> result = await customerController.GetCustomerAsync(customerId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetCustomerException)
    {
       // TODO: Handle GetCustomerException exception here
    }
    if (e is GetCustomerException2Exception)
    {
       // TODO: Handle GetCustomerException2Exception exception here
    }
    if (e is GetCustomerException3Exception)
    {
       // TODO: Handle GetCustomerException3Exception exception here
    }
    if (e is GetCustomerException4Exception)
    {
       // TODO: Handle GetCustomerException4Exception exception here
    }
    if (e is GetCustomerException5Exception)
    {
       // TODO: Handle GetCustomerException5Exception exception here
    }
    if (e is GetCustomerException6Exception)
    {
       // TODO: Handle GetCustomerException6Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | [`GetCustomerException`](../../doc/models/get-customer-exception.md) |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`GetCustomerException2Exception`](../../doc/models/get-customer-exception-2-exception.md) |
| 404 | Token Not Found. The Id may not exist or was entered incorrectly. | [`GetCustomerException3Exception`](../../doc/models/get-customer-exception-3-exception.md) |
| 410 | Token Not Available. The token has been deleted. | [`GetCustomerException4Exception`](../../doc/models/get-customer-exception-4-exception.md) |
| 424 | Failed Dependency: e.g. The profile represented by the profile-id may not exist or the profile-id was entered incorrectly. | [`GetCustomerException5Exception`](../../doc/models/get-customer-exception-5-exception.md) |
| 500 | Unexpected error. | [`GetCustomerException6Exception`](../../doc/models/get-customer-exception-6-exception.md) |


# Patch Customer

|  |  |  |
| --- | --- | --- |
|**Customers**<br>A Customer represents your tokenized customer information.<br>You should associate the Customer Id with the customer account on your systems.<br>A Customer can have one or more [Payment Instruments](#token-management_customer-payment-instrument_create-a-customer-payment-instrumentl) or [Shipping Addresses](#token-management_customer-shipping-address_create-a-customer-shipping-address) with one allocated as the Customers default.|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|**Updating a Customer**<br>Your system can use this API to update a Customers details including selecting a  [default Payment Instrument](#token-management_customer_update-a-customer_samplerequests-dropdown_update-customers-default-payment-instrument_liveconsole-tab-request-body) or [default Shipping Address](#token-management_customer_update-a-customer_samplerequests-dropdown_update-customers-default-shipping-address_liveconsole-tab-request-body) for use in payments.<br>Note: Updating a Customers [Payment Instrument](#token-management_customer-payment-instrument_update-a-customer-payment-instrument) or [Shipping Address](#token-management_customer-shipping-address_update-a-customer-shipping-address) details is performed using their own dedicated API resources.

```csharp
PatchCustomerAsync(
    string customerId,
    Models.PatchCustomerRequest patchCustomerRequest,
    string profileId = null,
    string ifMatch = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `customerId` | `string` | Template, Required | The Id of a Customer.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `patchCustomerRequest` | [`PatchCustomerRequest`](../../doc/models/patch-customer-request.md) | Body, Required | - |
| `profileId` | `string` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |
| `ifMatch` | `string` | Header, Optional | Contains an ETag value from a GET request to make the request conditional.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |

## Response Type

**200**: Returns an existing Customer associated with the supplied Id.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PatchCustomerResponse](../../doc/models/patch-customer-response.md).

## Example Usage

```csharp
string customerId = "customerId6";
PatchCustomerRequest patchCustomerRequest = new PatchCustomerRequest
{
};

try
{
    ApiResponse<PatchCustomerResponse> result = await customerController.PatchCustomerAsync(
        customerId,
        patchCustomerRequest
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PatchCustomerException)
    {
       // TODO: Handle PatchCustomerException exception here
    }
    if (e is PatchCustomerException2Exception)
    {
       // TODO: Handle PatchCustomerException2Exception exception here
    }
    if (e is PatchCustomerException3Exception)
    {
       // TODO: Handle PatchCustomerException3Exception exception here
    }
    if (e is PatchCustomerException4Exception)
    {
       // TODO: Handle PatchCustomerException4Exception exception here
    }
    if (e is PatchCustomerException5Exception)
    {
       // TODO: Handle PatchCustomerException5Exception exception here
    }
    if (e is PatchCustomerException6Exception)
    {
       // TODO: Handle PatchCustomerException6Exception exception here
    }
    if (e is PatchCustomerException7Exception)
    {
       // TODO: Handle PatchCustomerException7Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | [`PatchCustomerException`](../../doc/models/patch-customer-exception.md) |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`PatchCustomerException2Exception`](../../doc/models/patch-customer-exception-2-exception.md) |
| 404 | Token Not Found. The Id may not exist or was entered incorrectly. | [`PatchCustomerException3Exception`](../../doc/models/patch-customer-exception-3-exception.md) |
| 410 | Token Not Available. The token has been deleted. | [`PatchCustomerException4Exception`](../../doc/models/patch-customer-exception-4-exception.md) |
| 412 | Precondition Failed: The If-Match request header value does not match the current resources ETag | [`PatchCustomerException5Exception`](../../doc/models/patch-customer-exception-5-exception.md) |
| 424 | Failed Dependency: e.g. The profile represented by the profile-id may not exist or the profile-id was entered incorrectly. | [`PatchCustomerException6Exception`](../../doc/models/patch-customer-exception-6-exception.md) |
| 500 | Unexpected error. | [`PatchCustomerException7Exception`](../../doc/models/patch-customer-exception-7-exception.md) |


# Delete Customer

|  |  |  |
| --- | --- | --- |
|**Customers**<br>A Customer represents your tokenized customer information.<br>You should associate the Customer Id with the customer account on your systems.<br>A Customer can have one or more [Payment Instruments](#token-management_customer-payment-instrument_create-a-customer-payment-instrumentl) or [Shipping Addresses](#token-management_customer-shipping-address_create-a-customer-shipping-address) with one allocated as the Customers default.|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|**Deleting a Customer**<br>Your system can use this API to delete a complete Customer.<br>When a Customer is deleted all associated Payment Instruments & Shipping Addresses are deleted.<br>Any Instrument Identifiers representing the card number will also be deleted if they are not associated with any other Payment Instruments.<br>Note: Individual [Payment Instruments](#token-management_customer-payment-instrument_delete-a-customer-payment-instrument) or [Shipping Addresses](#token-management_customer-shipping-address_delete-a-customer-shipping-address) can be deleted via their own dedicated API resources.

```csharp
DeleteCustomerAsync(
    string customerId,
    string profileId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `customerId` | `string` | Template, Required | The Id of a Customer.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `profileId` | `string` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |

## Response Type

**204**: The request is fulfilled but does not need to return a body

`Task`

## Example Usage

```csharp
string customerId = "customerId6";
try
{
    await customerController.DeleteCustomerAsync(customerId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is DeleteCustomerException)
    {
       // TODO: Handle DeleteCustomerException exception here
    }
    if (e is DeleteCustomerException2Exception)
    {
       // TODO: Handle DeleteCustomerException2Exception exception here
    }
    if (e is DeleteCustomerException3Exception)
    {
       // TODO: Handle DeleteCustomerException3Exception exception here
    }
    if (e is DeleteCustomerException4Exception)
    {
       // TODO: Handle DeleteCustomerException4Exception exception here
    }
    if (e is DeleteCustomerException5Exception)
    {
       // TODO: Handle DeleteCustomerException5Exception exception here
    }
    if (e is DeleteCustomerException6Exception)
    {
       // TODO: Handle DeleteCustomerException6Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | [`DeleteCustomerException`](../../doc/models/delete-customer-exception.md) |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`DeleteCustomerException2Exception`](../../doc/models/delete-customer-exception-2-exception.md) |
| 404 | Token Not Found. The Id may not exist or was entered incorrectly. | [`DeleteCustomerException3Exception`](../../doc/models/delete-customer-exception-3-exception.md) |
| 410 | Token Not Available. The token has been deleted. | [`DeleteCustomerException4Exception`](../../doc/models/delete-customer-exception-4-exception.md) |
| 424 | Failed Dependency: e.g. The profile represented by the profile-id may not exist or the profile-id was entered incorrectly. | [`DeleteCustomerException5Exception`](../../doc/models/delete-customer-exception-5-exception.md) |
| 500 | Unexpected error. | [`DeleteCustomerException6Exception`](../../doc/models/delete-customer-exception-6-exception.md) |

