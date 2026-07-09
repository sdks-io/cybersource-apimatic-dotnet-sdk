# Customer Shipping Address

```csharp
CustomerShippingAddressController customerShippingAddressController = client.CustomerShippingAddressController;
```

## Class Name

`CustomerShippingAddressController`

## Methods

* [Post Customer Shipping Address](../../doc/controllers/customer-shipping-address.md#post-customer-shipping-address)
* [Get Customer Shipping Addresses List](../../doc/controllers/customer-shipping-address.md#get-customer-shipping-addresses-list)
* [Get Customer Shipping Address](../../doc/controllers/customer-shipping-address.md#get-customer-shipping-address)
* [Patch Customers Shipping Address](../../doc/controllers/customer-shipping-address.md#patch-customers-shipping-address)
* [Delete Customer Shipping Address](../../doc/controllers/customer-shipping-address.md#delete-customer-shipping-address)


# Post Customer Shipping Address

|  |  |  |
| --- | --- | --- |
|**Customer Shipping Address**<br>A Customer Shipping Address represents tokenized customer shipping information.<br>A [Customer](#token-management_customer_create-a-customer) can have [one or more Shipping Addresses](#token-management_customer-shipping-address_list-shipping-addresses-for-a-customer), with one allocated as the Customers default for use in payments.|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|**Creating a Customer Shipping Address**<br>Your system can use this API to create an existing Customers default or non default Shipping Address.<br>You can also create additional Customer Shipping Addresses via the [Payments API](#payments_payments_process-a-payment_samplerequests-dropdown_authorization-with-token-create_authorization-create-default-payment-instrument-shipping-address-for-existing-customer_liveconsole-tab-request-body).

```csharp
PostCustomerShippingAddressAsync(
    string customerId,
    Models.PostCustomerShippingAddressRequest postCustomerShippingAddressRequest,
    string profileId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `customerId` | `string` | Template, Required | The Id of a Customer.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `postCustomerShippingAddressRequest` | [`PostCustomerShippingAddressRequest`](../../doc/models/post-customer-shipping-address-request.md) | Body, Required | - |
| `profileId` | `string` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |

## Response Type

**201**: A new Shipping Address has been created.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PostCustomerShippingAddressResponse](../../doc/models/post-customer-shipping-address-response.md).

## Example Usage

```csharp
string customerId = "customerId6";
PostCustomerShippingAddressRequest postCustomerShippingAddressRequest = new PostCustomerShippingAddressRequest
{
};

try
{
    ApiResponse<PostCustomerShippingAddressResponse> result = await customerShippingAddressController.PostCustomerShippingAddressAsync(
        customerId,
        postCustomerShippingAddressRequest
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PostCustomerShippingAddressException)
    {
       // TODO: Handle PostCustomerShippingAddressException exception here
    }
    if (e is PostCustomerShippingAddressException2Exception)
    {
       // TODO: Handle PostCustomerShippingAddressException2Exception exception here
    }
    if (e is PostCustomerShippingAddressException3Exception)
    {
       // TODO: Handle PostCustomerShippingAddressException3Exception exception here
    }
    if (e is PostCustomerShippingAddressException4Exception)
    {
       // TODO: Handle PostCustomerShippingAddressException4Exception exception here
    }
    if (e is PostCustomerShippingAddressException5Exception)
    {
       // TODO: Handle PostCustomerShippingAddressException5Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | [`PostCustomerShippingAddressException`](../../doc/models/post-customer-shipping-address-exception.md) |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`PostCustomerShippingAddressException2Exception`](../../doc/models/post-customer-shipping-address-exception-2-exception.md) |
| 409 | Conflict. The token is linked to a Payment Instrument. | [`PostCustomerShippingAddressException3Exception`](../../doc/models/post-customer-shipping-address-exception-3-exception.md) |
| 424 | Failed Dependency: e.g. The profile represented by the profile-id may not exist or the profile-id was entered incorrectly. | [`PostCustomerShippingAddressException4Exception`](../../doc/models/post-customer-shipping-address-exception-4-exception.md) |
| 500 | Unexpected error. | [`PostCustomerShippingAddressException5Exception`](../../doc/models/post-customer-shipping-address-exception-5-exception.md) |


# Get Customer Shipping Addresses List

|  |  |  |
| --- | --- | --- |
|**Customer Shipping Address**<br>A Customer Shipping Address represents tokenized customer shipping information.<br>A [Customer](#token-management_customer_create-a-customer) can have [one or more Shipping Addresses](#token-management_customer-shipping-address_list-shipping-addresses-for-a-customer), with one allocated as the Customers default for use in payments.|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|**Retrieving all Customer Shipping Addresses**<br>Your system can use this API to retrieve all existing Shipping Addresses for a Customer.

```csharp
GetCustomerShippingAddressesListAsync(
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

**200**: Returns all existing Shipping Addresses associated with the supplied Id.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ShippingAddressListForCustomer](../../doc/models/shipping-address-list-for-customer.md).

## Example Usage

```csharp
string customerId = "customerId6";
long? offset = 0L;
long? limit = 20L;
try
{
    ApiResponse<ShippingAddressListForCustomer> result = await customerShippingAddressController.GetCustomerShippingAddressesListAsync(
        customerId,
        null,
        offset,
        limit
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetCustomerShippingAddressesListException)
    {
       // TODO: Handle GetCustomerShippingAddressesListException exception here
    }
    if (e is GetCustomerShippingAddressesListException2Exception)
    {
       // TODO: Handle GetCustomerShippingAddressesListException2Exception exception here
    }
    if (e is GetCustomerShippingAddressesListException3Exception)
    {
       // TODO: Handle GetCustomerShippingAddressesListException3Exception exception here
    }
    if (e is GetCustomerShippingAddressesListException4Exception)
    {
       // TODO: Handle GetCustomerShippingAddressesListException4Exception exception here
    }
    if (e is GetCustomerShippingAddressesListException5Exception)
    {
       // TODO: Handle GetCustomerShippingAddressesListException5Exception exception here
    }
    if (e is GetCustomerShippingAddressesListException6Exception)
    {
       // TODO: Handle GetCustomerShippingAddressesListException6Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | [`GetCustomerShippingAddressesListException`](../../doc/models/get-customer-shipping-addresses-list-exception.md) |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`GetCustomerShippingAddressesListException2Exception`](../../doc/models/get-customer-shipping-addresses-list-exception-2-exception.md) |
| 404 | Token Not Found. The Id may not exist or was entered incorrectly. | [`GetCustomerShippingAddressesListException3Exception`](../../doc/models/get-customer-shipping-addresses-list-exception-3-exception.md) |
| 410 | Token Not Available. The token has been deleted. | [`GetCustomerShippingAddressesListException4Exception`](../../doc/models/get-customer-shipping-addresses-list-exception-4-exception.md) |
| 424 | Failed Dependency: e.g. The profile represented by the profile-id may not exist or the profile-id was entered incorrectly. | [`GetCustomerShippingAddressesListException5Exception`](../../doc/models/get-customer-shipping-addresses-list-exception-5-exception.md) |
| 500 | Unexpected error. | [`GetCustomerShippingAddressesListException6Exception`](../../doc/models/get-customer-shipping-addresses-list-exception-6-exception.md) |


# Get Customer Shipping Address

|  |  |  |
| --- | --- | --- |
|**Customer Shipping Address**<br>A Customer Shipping Address represents tokenized customer shipping information.<br>A [Customer](#token-management_customer_create-a-customer) can have [one or more Shipping Addresses](#token-management_customer-shipping-address_list-shipping-addresses-for-a-customer), with one allocated as the Customers default for use in payments.|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|**Retrieving a Customer Shipping Address**<br>Your system can use this API to retrieve an existing Shipping Address for a Customer.<br>To perform a payment with a particular Shipping Address simply specify the [Shipping Address Id in the payments request](#payments_payments_process-a-payment_samplerequests-dropdown_authorization-using-tokens_authorization-with-customer-payment-instrument-and-shipping-address-token-id_liveconsole-tab-request-body).

```csharp
GetCustomerShippingAddressAsync(
    string customerId,
    string shippingAddressId,
    string profileId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `customerId` | `string` | Template, Required | The Id of a Customer.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `shippingAddressId` | `string` | Template, Required | The Id of a shipping address.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `profileId` | `string` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |

## Response Type

**200**: Returns an existing Shipping Address associated with the supplied Id.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetCustomerShippingAddressResponse](../../doc/models/get-customer-shipping-address-response.md).

## Example Usage

```csharp
string customerId = "customerId6";
string shippingAddressId = "shippingAddressId2";
try
{
    ApiResponse<GetCustomerShippingAddressResponse> result = await customerShippingAddressController.GetCustomerShippingAddressAsync(
        customerId,
        shippingAddressId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetCustomerShippingAddressException)
    {
       // TODO: Handle GetCustomerShippingAddressException exception here
    }
    if (e is GetCustomerShippingAddressException2Exception)
    {
       // TODO: Handle GetCustomerShippingAddressException2Exception exception here
    }
    if (e is GetCustomerShippingAddressException3Exception)
    {
       // TODO: Handle GetCustomerShippingAddressException3Exception exception here
    }
    if (e is GetCustomerShippingAddressException4Exception)
    {
       // TODO: Handle GetCustomerShippingAddressException4Exception exception here
    }
    if (e is GetCustomerShippingAddressException5Exception)
    {
       // TODO: Handle GetCustomerShippingAddressException5Exception exception here
    }
    if (e is GetCustomerShippingAddressException6Exception)
    {
       // TODO: Handle GetCustomerShippingAddressException6Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | [`GetCustomerShippingAddressException`](../../doc/models/get-customer-shipping-address-exception.md) |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`GetCustomerShippingAddressException2Exception`](../../doc/models/get-customer-shipping-address-exception-2-exception.md) |
| 404 | Token Not Found. The Id may not exist or was entered incorrectly. | [`GetCustomerShippingAddressException3Exception`](../../doc/models/get-customer-shipping-address-exception-3-exception.md) |
| 410 | Token Not Available. The token has been deleted. | [`GetCustomerShippingAddressException4Exception`](../../doc/models/get-customer-shipping-address-exception-4-exception.md) |
| 424 | Failed Dependency: e.g. The profile represented by the profile-id may not exist or the profile-id was entered incorrectly. | [`GetCustomerShippingAddressException5Exception`](../../doc/models/get-customer-shipping-address-exception-5-exception.md) |
| 500 | Unexpected error. | [`GetCustomerShippingAddressException6Exception`](../../doc/models/get-customer-shipping-address-exception-6-exception.md) |


# Patch Customers Shipping Address

|  |  |  |
| --- | --- | --- |
|**Customer Shipping Address**<br>A Customer Shipping Address represents tokenized customer shipping information.<br>A [Customer](#token-management_customer_create-a-customer) can have [one or more Shipping Addresses](#token-management_customer-shipping-address_list-shipping-addresses-for-a-customer), with one allocated as the Customers default for use in payments.|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|**Updating a Customers Shipping Address**<br>Your system can use this API to update an existing Shipping Addresses for a Customer, including selecting a [default Shipping Address](#token-management_customer-shipping-address_update-a-customer-shipping-address_samplerequests-dropdown_make-customer-shipping-address-the-default_liveconsole-tab-request-body) for use in payments.

```csharp
PatchCustomersShippingAddressAsync(
    string customerId,
    string shippingAddressId,
    Models.PatchCustomerShippingAddressRequest patchCustomerShippingAddressRequest,
    string profileId = null,
    string ifMatch = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `customerId` | `string` | Template, Required | The Id of a Customer.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `shippingAddressId` | `string` | Template, Required | The Id of a shipping address.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `patchCustomerShippingAddressRequest` | [`PatchCustomerShippingAddressRequest`](../../doc/models/patch-customer-shipping-address-request.md) | Body, Required | - |
| `profileId` | `string` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |
| `ifMatch` | `string` | Header, Optional | Contains an ETag value from a GET request to make the request conditional.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |

## Response Type

**200**: Returns an existing Shipping Address associated with the supplied Id.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PatchCustomersShippingAddressResponse](../../doc/models/patch-customers-shipping-address-response.md).

## Example Usage

```csharp
string customerId = "customerId6";
string shippingAddressId = "shippingAddressId2";
PatchCustomerShippingAddressRequest patchCustomerShippingAddressRequest = new PatchCustomerShippingAddressRequest
{
};

try
{
    ApiResponse<PatchCustomersShippingAddressResponse> result = await customerShippingAddressController.PatchCustomersShippingAddressAsync(
        customerId,
        shippingAddressId,
        patchCustomerShippingAddressRequest
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PatchCustomersShippingAddressException)
    {
       // TODO: Handle PatchCustomersShippingAddressException exception here
    }
    if (e is PatchCustomersShippingAddressException2Exception)
    {
       // TODO: Handle PatchCustomersShippingAddressException2Exception exception here
    }
    if (e is PatchCustomersShippingAddressException3Exception)
    {
       // TODO: Handle PatchCustomersShippingAddressException3Exception exception here
    }
    if (e is PatchCustomersShippingAddressException4Exception)
    {
       // TODO: Handle PatchCustomersShippingAddressException4Exception exception here
    }
    if (e is PatchCustomersShippingAddressException5Exception)
    {
       // TODO: Handle PatchCustomersShippingAddressException5Exception exception here
    }
    if (e is PatchCustomersShippingAddressException6Exception)
    {
       // TODO: Handle PatchCustomersShippingAddressException6Exception exception here
    }
    if (e is PatchCustomersShippingAddressException7Exception)
    {
       // TODO: Handle PatchCustomersShippingAddressException7Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | [`PatchCustomersShippingAddressException`](../../doc/models/patch-customers-shipping-address-exception.md) |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`PatchCustomersShippingAddressException2Exception`](../../doc/models/patch-customers-shipping-address-exception-2-exception.md) |
| 404 | Token Not Found. The Id may not exist or was entered incorrectly. | [`PatchCustomersShippingAddressException3Exception`](../../doc/models/patch-customers-shipping-address-exception-3-exception.md) |
| 410 | Token Not Available. The token has been deleted. | [`PatchCustomersShippingAddressException4Exception`](../../doc/models/patch-customers-shipping-address-exception-4-exception.md) |
| 412 | Precondition Failed: The If-Match request header value does not match the current resources ETag | [`PatchCustomersShippingAddressException5Exception`](../../doc/models/patch-customers-shipping-address-exception-5-exception.md) |
| 424 | Failed Dependency: e.g. The profile represented by the profile-id may not exist or the profile-id was entered incorrectly. | [`PatchCustomersShippingAddressException6Exception`](../../doc/models/patch-customers-shipping-address-exception-6-exception.md) |
| 500 | Unexpected error. | [`PatchCustomersShippingAddressException7Exception`](../../doc/models/patch-customers-shipping-address-exception-7-exception.md) |


# Delete Customer Shipping Address

|  |  |  |
| --- | --- | --- |
|**Customer Shipping Address**<br>A Customer Shipping Address represents tokenized customer shipping information.<br>A [Customer](#token-management_customer_create-a-customer) can have [one or more Shipping Addresses](#token-management_customer-shipping-address_list-shipping-addresses-for-a-customer), with one allocated as the Customers default for use in payments.|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|**Deleting a Customers Shipping Address**<br>Your system can use this API to delete an existing Shipping Address for a Customer.<br>If a customer has more than one Shipping Address then the default Shipping Address cannot be deleted without first selecting a [new default Shipping Address](#token-management_customer-shipping-address_update-a-customer-shipping-address_samplerequests-dropdown_make-customer-shipping-address-the-default_liveconsole-tab-request-body).

```csharp
DeleteCustomerShippingAddressAsync(
    string customerId,
    string shippingAddressId,
    string profileId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `customerId` | `string` | Template, Required | The Id of a Customer.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `shippingAddressId` | `string` | Template, Required | The Id of a shipping address.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `profileId` | `string` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |

## Response Type

**204**: The request is fulfilled but does not need to return a body

`Task`

## Example Usage

```csharp
string customerId = "customerId6";
string shippingAddressId = "shippingAddressId2";
try
{
    await customerShippingAddressController.DeleteCustomerShippingAddressAsync(
        customerId,
        shippingAddressId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is DeleteCustomerShippingAddressException)
    {
       // TODO: Handle DeleteCustomerShippingAddressException exception here
    }
    if (e is DeleteCustomerShippingAddressException2Exception)
    {
       // TODO: Handle DeleteCustomerShippingAddressException2Exception exception here
    }
    if (e is DeleteCustomerShippingAddressException3Exception)
    {
       // TODO: Handle DeleteCustomerShippingAddressException3Exception exception here
    }
    if (e is DeleteCustomerShippingAddressException4Exception)
    {
       // TODO: Handle DeleteCustomerShippingAddressException4Exception exception here
    }
    if (e is DeleteCustomerShippingAddressException5Exception)
    {
       // TODO: Handle DeleteCustomerShippingAddressException5Exception exception here
    }
    if (e is DeleteCustomerShippingAddressException6Exception)
    {
       // TODO: Handle DeleteCustomerShippingAddressException6Exception exception here
    }
    if (e is DeleteCustomerShippingAddressException7Exception)
    {
       // TODO: Handle DeleteCustomerShippingAddressException7Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | [`DeleteCustomerShippingAddressException`](../../doc/models/delete-customer-shipping-address-exception.md) |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`DeleteCustomerShippingAddressException2Exception`](../../doc/models/delete-customer-shipping-address-exception-2-exception.md) |
| 404 | Token Not Found. The Id may not exist or was entered incorrectly. | [`DeleteCustomerShippingAddressException3Exception`](../../doc/models/delete-customer-shipping-address-exception-3-exception.md) |
| 409 | Conflict. The token is linked to a Payment Instrument. | [`DeleteCustomerShippingAddressException4Exception`](../../doc/models/delete-customer-shipping-address-exception-4-exception.md) |
| 410 | Token Not Available. The token has been deleted. | [`DeleteCustomerShippingAddressException5Exception`](../../doc/models/delete-customer-shipping-address-exception-5-exception.md) |
| 424 | Failed Dependency: e.g. The profile represented by the profile-id may not exist or the profile-id was entered incorrectly. | [`DeleteCustomerShippingAddressException6Exception`](../../doc/models/delete-customer-shipping-address-exception-6-exception.md) |
| 500 | Unexpected error. | [`DeleteCustomerShippingAddressException7Exception`](../../doc/models/delete-customer-shipping-address-exception-7-exception.md) |

