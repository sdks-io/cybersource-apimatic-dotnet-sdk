# Subscriptions

Create and manage Recurring Subscriptions.

You have option to link subscription to plan or create independent subscriptions.

```csharp
SubscriptionsController subscriptionsController = client.SubscriptionsController;
```

## Class Name

`SubscriptionsController`

## Methods

* [Create Subscription](../../doc/controllers/subscriptions.md#create-subscription)
* [Get All Subscriptions](../../doc/controllers/subscriptions.md#get-all-subscriptions)
* [Get Subscription](../../doc/controllers/subscriptions.md#get-subscription)
* [Update Subscription](../../doc/controllers/subscriptions.md#update-subscription)
* [Cancel Subscription](../../doc/controllers/subscriptions.md#cancel-subscription)
* [Suspend Subscription](../../doc/controllers/subscriptions.md#suspend-subscription)
* [Activate Subscription](../../doc/controllers/subscriptions.md#activate-subscription)
* [Get Subscription Code](../../doc/controllers/subscriptions.md#get-subscription-code)
* [Subscriptions Id Payments Get](../../doc/controllers/subscriptions.md#subscriptions-id-payments-get)
* [Subscriptions Id Payments Put](../../doc/controllers/subscriptions.md#subscriptions-id-payments-put)


# Create Subscription

Create a Recurring Billing Subscription

```csharp
CreateSubscriptionAsync(
    Models.CreateSubscriptionRequest createSubscriptionRequest)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `createSubscriptionRequest` | [`CreateSubscriptionRequest`](../../doc/models/create-subscription-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreateSubscriptionResponse](../../doc/models/create-subscription-response.md).

## Example Usage

```csharp
CreateSubscriptionRequest createSubscriptionRequest = new CreateSubscriptionRequest
{
    ClientReferenceInformation = new ClientReferenceInformation3
    {
        Code = "TC501713",
    },
    SubscriptionInformation = new SubscriptionInformation
    {
        Name = "Subscription with PlanId",
        StartDate = "2025-06-11",
        PlanId = "6868912495476705603955",
        OriginalTransactionId = "016153570198200",
    },
    PaymentInformation = new PaymentInformation39
    {
        Customer = new Customer59
        {
            Id = "C24F5921EB870D99E053AF598E0A4105",
        },
    },
};

try
{
    ApiResponse<CreateSubscriptionResponse> result = await subscriptionsController.CreateSubscriptionAsync(createSubscriptionRequest);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateSubscriptionException)
    {
       // TODO: Handle CreateSubscriptionException exception here
    }
    if (e is CreateSubscriptionException2Exception)
    {
       // TODO: Handle CreateSubscriptionException2Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`CreateSubscriptionException`](../../doc/models/create-subscription-exception.md) |
| 502 | Unexpected system error or system timeout. | [`CreateSubscriptionException2Exception`](../../doc/models/create-subscription-exception-2-exception.md) |


# Get All Subscriptions

Retrieve Subscriptions by Subscription Code & Subscription Status.

```csharp
GetAllSubscriptionsAsync(
    int? offset = null,
    int? limit = null,
    string code = null,
    string status = null,
    string customerId = null,
    string clientReferenceInformationCode = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `offset` | `int?` | Query, Optional | Page offset number. |
| `limit` | `int?` | Query, Optional | Number of items to be returned. Default - `20`, Max - `100` |
| `code` | `string` | Query, Optional | Filter by Subscription Code |
| `status` | `string` | Query, Optional | Filter by Subscription Status |
| `customerId` | `string` | Query, Optional | Filter by Customer Id |
| `clientReferenceInformationCode` | `string` | Query, Optional | Filter by Client Reference Information Code / Merchant Reference Number |

## Response Type

**200**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetAllSubscriptionsResponse](../../doc/models/get-all-subscriptions-response.md).

## Example Usage

```csharp
try
{
    ApiResponse<GetAllSubscriptionsResponse> result = await subscriptionsController.GetAllSubscriptionsAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetAllSubscriptionsException)
    {
       // TODO: Handle GetAllSubscriptionsException exception here
    }
    if (e is GetAllSubscriptionsException2Exception)
    {
       // TODO: Handle GetAllSubscriptionsException2Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`GetAllSubscriptionsException`](../../doc/models/get-all-subscriptions-exception.md) |
| 502 | Unexpected system error or system timeout. | [`GetAllSubscriptionsException2Exception`](../../doc/models/get-all-subscriptions-exception-2-exception.md) |


# Get Subscription

Get a Subscription by Subscription Id

```csharp
GetSubscriptionAsync(
    string id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | Subscription Id |

## Response Type

**200**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetSubscriptionResponse](../../doc/models/get-subscription-response.md).

## Example Usage

```csharp
string id = "id0";
try
{
    ApiResponse<GetSubscriptionResponse> result = await subscriptionsController.GetSubscriptionAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetSubscriptionException)
    {
       // TODO: Handle GetSubscriptionException exception here
    }
    if (e is GetSubscriptionException2Exception)
    {
       // TODO: Handle GetSubscriptionException2Exception exception here
    }
    if (e is GetSubscriptionException3Exception)
    {
       // TODO: Handle GetSubscriptionException3Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`GetSubscriptionException`](../../doc/models/get-subscription-exception.md) |
| 404 | Not found. | [`GetSubscriptionException2Exception`](../../doc/models/get-subscription-exception-2-exception.md) |
| 502 | Unexpected system error or system timeout. | [`GetSubscriptionException3Exception`](../../doc/models/get-subscription-exception-3-exception.md) |


# Update Subscription

Update a Subscription by Subscription Id

```csharp
UpdateSubscriptionAsync(
    string id,
    Models.UpdateSubscription updateSubscription)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | Subscription Id |
| `updateSubscription` | [`UpdateSubscription`](../../doc/models/update-subscription.md) | Body, Required | Update Subscription |

## Response Type

**200**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdateSubscriptionResponse](../../doc/models/update-subscription-response.md).

## Example Usage

```csharp
string id = "id0";
UpdateSubscription updateSubscription = new UpdateSubscription
{
};

try
{
    ApiResponse<UpdateSubscriptionResponse> result = await subscriptionsController.UpdateSubscriptionAsync(
        id,
        updateSubscription
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdateSubscriptionException)
    {
       // TODO: Handle UpdateSubscriptionException exception here
    }
    if (e is UpdateSubscriptionException2Exception)
    {
       // TODO: Handle UpdateSubscriptionException2Exception exception here
    }
    if (e is UpdateSubscriptionException3Exception)
    {
       // TODO: Handle UpdateSubscriptionException3Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`UpdateSubscriptionException`](../../doc/models/update-subscription-exception.md) |
| 404 | Not found. | [`UpdateSubscriptionException2Exception`](../../doc/models/update-subscription-exception-2-exception.md) |
| 502 | Unexpected system error or system timeout. | [`UpdateSubscriptionException3Exception`](../../doc/models/update-subscription-exception-3-exception.md) |


# Cancel Subscription

Cancel a Subscription

```csharp
CancelSubscriptionAsync(
    string id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | Subscription Id |

## Response Type

**202**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CancelSubscriptionResponse](../../doc/models/cancel-subscription-response.md).

## Example Usage

```csharp
string id = "id0";
try
{
    ApiResponse<CancelSubscriptionResponse> result = await subscriptionsController.CancelSubscriptionAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CancelSubscriptionException)
    {
       // TODO: Handle CancelSubscriptionException exception here
    }
    if (e is CancelSubscriptionException2Exception)
    {
       // TODO: Handle CancelSubscriptionException2Exception exception here
    }
    if (e is CancelSubscriptionException3Exception)
    {
       // TODO: Handle CancelSubscriptionException3Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`CancelSubscriptionException`](../../doc/models/cancel-subscription-exception.md) |
| 404 | Not found. | [`CancelSubscriptionException2Exception`](../../doc/models/cancel-subscription-exception-2-exception.md) |
| 502 | Unexpected system error or system timeout. | [`CancelSubscriptionException3Exception`](../../doc/models/cancel-subscription-exception-3-exception.md) |


# Suspend Subscription

Suspend a Subscription

```csharp
SuspendSubscriptionAsync(
    string id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | Subscription Id |

## Response Type

**202**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.SuspendSubscriptionResponse](../../doc/models/suspend-subscription-response.md).

## Example Usage

```csharp
string id = "id0";
try
{
    ApiResponse<SuspendSubscriptionResponse> result = await subscriptionsController.SuspendSubscriptionAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is SuspendSubscriptionException)
    {
       // TODO: Handle SuspendSubscriptionException exception here
    }
    if (e is SuspendSubscriptionException2Exception)
    {
       // TODO: Handle SuspendSubscriptionException2Exception exception here
    }
    if (e is SuspendSubscriptionException3Exception)
    {
       // TODO: Handle SuspendSubscriptionException3Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`SuspendSubscriptionException`](../../doc/models/suspend-subscription-exception.md) |
| 404 | Not found. | [`SuspendSubscriptionException2Exception`](../../doc/models/suspend-subscription-exception-2-exception.md) |
| 502 | Unexpected system error or system timeout. | [`SuspendSubscriptionException3Exception`](../../doc/models/suspend-subscription-exception-3-exception.md) |


# Activate Subscription

# Reactivating a Suspended Subscription

You can reactivate a suspended subscription for the next billing cycle. You cannot reactivate a canceled or completed subscription.

You can specify whether you want to process missed payments for the period during which the subscription was suspended using the `processMissedPayments` query parameter by setting it to true or false.
If no value is specified, the system will default to `true`.

**Important:** The "processMissedPayments" query parameter is only effective when the Ask each time before reactivating option is selected in the reactivation settings. If any other option is chosen, the value provided in the request will be ignored by the system. For more information, see the [Recurring Billing User Guide](https://developer.cybersource.com/docs/cybs/en-us/recurring-billing/user/all/rest/recurring-billing-user/recurring-billing-user-about-guide.html).

You can check how many payments were missed and the total amount by retrieving the subscription details, where you will find the `reactivationInformation` object. See: [Retrieving a Subscription](https://developer.cybersource.com/docs/cybs/en-us/recurring-billing/developer/all/rest/recurring-billing-dev/recur-bill-subscriptions/recur-bill-getting-a-subscription.html).

```csharp
ActivateSubscriptionAsync(
    string id,
    bool? processMissedPayments = true)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | Subscription Id |
| `processMissedPayments` | `bool?` | Query, Optional | Indicates if missed payments should be processed from the period when the subscription was suspended. By default, this is set to true.<br>When any option other than "Ask each time before reactivating" is selected in the reactivation settings, the value that you enter will be ignored.<br><br>**Default**: `true` |

## Response Type

**200**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ActivateSubscriptionResponse](../../doc/models/activate-subscription-response.md).

## Example Usage

```csharp
string id = "id0";
bool? processMissedPayments = true;
try
{
    ApiResponse<ActivateSubscriptionResponse> result = await subscriptionsController.ActivateSubscriptionAsync(
        id,
        processMissedPayments
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ActivateSubscriptionException)
    {
       // TODO: Handle ActivateSubscriptionException exception here
    }
    if (e is ActivateSubscriptionException2Exception)
    {
       // TODO: Handle ActivateSubscriptionException2Exception exception here
    }
    if (e is ActivateSubscriptionException3Exception)
    {
       // TODO: Handle ActivateSubscriptionException3Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ActivateSubscriptionException`](../../doc/models/activate-subscription-exception.md) |
| 404 | Not found. | [`ActivateSubscriptionException2Exception`](../../doc/models/activate-subscription-exception-2-exception.md) |
| 502 | Unexpected system error or system timeout. | [`ActivateSubscriptionException3Exception`](../../doc/models/activate-subscription-exception-3-exception.md) |


# Get Subscription Code

Get a Unique Subscription Code

```csharp
GetSubscriptionCodeAsync()
```

## Response Type

**200**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetSubscriptionCodeResponse](../../doc/models/get-subscription-code-response.md).

## Example Usage

```csharp
try
{
    ApiResponse<GetSubscriptionCodeResponse> result = await subscriptionsController.GetSubscriptionCodeAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetSubscriptionCodeException)
    {
       // TODO: Handle GetSubscriptionCodeException exception here
    }
    if (e is GetSubscriptionCodeException2Exception)
    {
       // TODO: Handle GetSubscriptionCodeException2Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`GetSubscriptionCodeException`](../../doc/models/get-subscription-code-exception.md) |
| 502 | Unexpected system error or system timeout. | [`GetSubscriptionCodeException2Exception`](../../doc/models/get-subscription-code-exception-2-exception.md) |


# Subscriptions Id Payments Get

Retrieve a list of payments for a specific subscription by its ID.

```csharp
SubscriptionsIdPaymentsGetAsync(
    string id,
    int? offset = null,
    int? limit = null,
    int? scheduledPaymentsCount = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | Subscription Id |
| `offset` | `int?` | Query, Optional | Page offset number. |
| `limit` | `int?` | Query, Optional | Number of items to be returned. Default - `20`, Max - `100` |
| `scheduledPaymentsCount` | `int?` | Query, Optional | Number of existing scheduled payments to be returned. Default - `5`, Max - `9999` |

## Response Type

**200**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetSubscriptionsPaymentsResponse](../../doc/models/get-subscriptions-payments-response.md).

## Example Usage

```csharp
string id = "id0";
try
{
    ApiResponse<GetSubscriptionsPaymentsResponse> result = await subscriptionsController.SubscriptionsIdPaymentsGetAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is SubscriptionsIdPaymentsGetException)
    {
       // TODO: Handle SubscriptionsIdPaymentsGetException exception here
    }
    if (e is SubscriptionsIdPaymentsGetException2Exception)
    {
       // TODO: Handle SubscriptionsIdPaymentsGetException2Exception exception here
    }
    if (e is SubscriptionsIdPaymentsGetException3Exception)
    {
       // TODO: Handle SubscriptionsIdPaymentsGetException3Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`SubscriptionsIdPaymentsGetException`](../../doc/models/subscriptions-id-payments-get-exception.md) |
| 404 | Not found. | [`SubscriptionsIdPaymentsGetException2Exception`](../../doc/models/subscriptions-id-payments-get-exception-2-exception.md) |
| 502 | Unexpected system error or system timeout. | [`SubscriptionsIdPaymentsGetException3Exception`](../../doc/models/subscriptions-id-payments-get-exception-3-exception.md) |


# Subscriptions Id Payments Put

Modifies the state of a subscription's payments.
Currently, the only possible modifications are "skipping" and "restoring" payments.
Marking a payment as "skipped" means it will not be processed when its scheduled time arrives. "Restoring" a payment removes it from the list of payments to be skipped.

```csharp
SubscriptionsIdPaymentsPutAsync(
    string id,
    Models.UpdatePayments updatePayments)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | Subscription Id |
| `updatePayments` | [`UpdatePayments`](../../doc/models/update-payments.md) | Body, Required | Modify payments of a subscription |

## Response Type

**200**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetSubscriptionsPaymentsResponse1](../../doc/models/get-subscriptions-payments-response-1.md).

## Example Usage

```csharp
string id = "id0";
UpdatePayments updatePayments = new UpdatePayments
{
};

try
{
    ApiResponse<GetSubscriptionsPaymentsResponse1> result = await subscriptionsController.SubscriptionsIdPaymentsPutAsync(
        id,
        updatePayments
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is SubscriptionsIdPaymentsPutException)
    {
       // TODO: Handle SubscriptionsIdPaymentsPutException exception here
    }
    if (e is SubscriptionsIdPaymentsPutException2Exception)
    {
       // TODO: Handle SubscriptionsIdPaymentsPutException2Exception exception here
    }
    if (e is SubscriptionsIdPaymentsPutException3Exception)
    {
       // TODO: Handle SubscriptionsIdPaymentsPutException3Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`SubscriptionsIdPaymentsPutException`](../../doc/models/subscriptions-id-payments-put-exception.md) |
| 404 | Not found. | [`SubscriptionsIdPaymentsPutException2Exception`](../../doc/models/subscriptions-id-payments-put-exception-2-exception.md) |
| 502 | Unexpected system error or system timeout. | [`SubscriptionsIdPaymentsPutException3Exception`](../../doc/models/subscriptions-id-payments-put-exception-3-exception.md) |

