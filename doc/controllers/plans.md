# Plans

Create and manage Plans for subscriptions.

```csharp
PlansController plansController = client.PlansController;
```

## Class Name

`PlansController`

## Methods

* [Create Plan](../../doc/controllers/plans.md#create-plan)
* [Get Plans](../../doc/controllers/plans.md#get-plans)
* [Get Plan](../../doc/controllers/plans.md#get-plan)
* [Update Plan](../../doc/controllers/plans.md#update-plan)
* [Delete Plan](../../doc/controllers/plans.md#delete-plan)
* [Activate Plan](../../doc/controllers/plans.md#activate-plan)
* [Deactivate Plan](../../doc/controllers/plans.md#deactivate-plan)
* [Get Plan Code](../../doc/controllers/plans.md#get-plan-code)


# Create Plan

The recurring billing service enables you to manage payment plans and subscriptions for recurring payment schedules. It securely stores your customer's payment information and personal data within secure Visa data centers, reducing storage risks and PCI DSS scope through the use of *Token Management* (*TMS*).

The three key elements of *Cybersource* Recurring Billing are:

-  **Token**: stores customer billing, shipping, and payment details.

-  **Plan**: stores the billing schedule.

-  **Subscription**: combines the token and plan, and defines the subscription start date, name, and description.

The APIs in this section demonstrate the management of the Plans and Subscriptions. For Tokens please refer to [Token Management](#token-management)
The availability of API features for a merchant can depend on the portfolio configuration and may need to be enabled at the portfolio level before they can be added to merchant accounts.

```csharp
CreatePlanAsync(
    Models.CreatePlanRequest createPlanRequest)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `createPlanRequest` | [`CreatePlanRequest`](../../doc/models/create-plan-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreatePlanResponse](../../doc/models/create-plan-response.md).

## Example Usage

```csharp
CreatePlanRequest createPlanRequest = new CreatePlanRequest
{
    PlanInformation = new PlanInformation
    {
        Name = "Gold Plan",
        BillingPeriod = new BillingPeriod
        {
            Length = "1",
            Unit = "M",
        },
        Description = "New Gold Plan",
        BillingCycles = new BillingCycles
        {
            Total = "12",
        },
    },
    OrderInformation = new OrderInformation48
    {
        AmountDetails = new AmountDetails47
        {
            Currency = "USD",
            BillingAmount = "10",
            SetupFee = "2",
        },
    },
};

try
{
    ApiResponse<CreatePlanResponse> result = await plansController.CreatePlanAsync(createPlanRequest);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreatePlanException)
    {
       // TODO: Handle CreatePlanException exception here
    }
    if (e is CreatePlanException2Exception)
    {
       // TODO: Handle CreatePlanException2Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`CreatePlanException`](../../doc/models/create-plan-exception.md) |
| 502 | Unexpected system error or system timeout. | [`CreatePlanException2Exception`](../../doc/models/create-plan-exception-2-exception.md) |


# Get Plans

Retrieve Plans by Plan Code & Plan Status.

```csharp
GetPlansAsync(
    int? offset = null,
    int? limit = null,
    string code = null,
    string status = null,
    string name = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `offset` | `int?` | Query, Optional | Page offset number. |
| `limit` | `int?` | Query, Optional | Number of items to be returned. Default - `20`, Max - `100` |
| `code` | `string` | Query, Optional | Filter by Plan Code |
| `status` | `string` | Query, Optional | Filter by Plan Status |
| `name` | `string` | Query, Optional | Filter by Plan Name. (First sub string or full string) **[Not Recommended]** |

## Response Type

**200**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetAllPlansResponse](../../doc/models/get-all-plans-response.md).

## Example Usage

```csharp
try
{
    ApiResponse<GetAllPlansResponse> result = await plansController.GetPlansAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetPlansException)
    {
       // TODO: Handle GetPlansException exception here
    }
    if (e is GetPlansException2Exception)
    {
       // TODO: Handle GetPlansException2Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`GetPlansException`](../../doc/models/get-plans-exception.md) |
| 502 | Unexpected system error or system timeout. | [`GetPlansException2Exception`](../../doc/models/get-plans-exception-2-exception.md) |


# Get Plan

Retrieve a Plan details by Plan Id.

```csharp
GetPlanAsync(
    string id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | Plan Id |

## Response Type

**200**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetPlanResponse](../../doc/models/get-plan-response.md).

## Example Usage

```csharp
string id = "id0";
try
{
    ApiResponse<GetPlanResponse> result = await plansController.GetPlanAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetPlanException)
    {
       // TODO: Handle GetPlanException exception here
    }
    if (e is GetPlanException2Exception)
    {
       // TODO: Handle GetPlanException2Exception exception here
    }
    if (e is GetPlanException3Exception)
    {
       // TODO: Handle GetPlanException3Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`GetPlanException`](../../doc/models/get-plan-exception.md) |
| 404 | Not found. | [`GetPlanException2Exception`](../../doc/models/get-plan-exception-2-exception.md) |
| 502 | Unexpected system error or system timeout. | [`GetPlanException3Exception`](../../doc/models/get-plan-exception-3-exception.md) |


# Update Plan

Update a Plan

Plan in `DRAFT` status

- All updates are allowed on Plan with `DRAFT` status

Plan in `ACTIVE` status [Following fields are **Not Updatable**]

- `planInformation.billingPeriod`
- `planInformation.billingCycles` [Update is only allowed to **increase** billingCycles]
- `orderInformation.amountDetails.currency`

```csharp
UpdatePlanAsync(
    string id,
    Models.UpdatePlanRequest updatePlanRequest)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | Plan Id |
| `updatePlanRequest` | [`UpdatePlanRequest`](../../doc/models/update-plan-request.md) | Body, Required | - |

## Response Type

**200**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdatePlanResponse](../../doc/models/update-plan-response.md).

## Example Usage

```csharp
string id = "id0";
UpdatePlanRequest updatePlanRequest = new UpdatePlanRequest
{
    PlanInformation = new PlanInformation4
    {
        Name = "Gold Plan NA",
        Description = "Updated Gold Plan",
        BillingPeriod = new BillingPeriod
        {
            Length = "2",
            Unit = "W",
        },
        BillingCycles = new BillingCycles
        {
            Total = "11",
        },
    },
    ProcessingInformation = new ProcessingInformation64
    {
        SubscriptionBillingOptions = new SubscriptionBillingOptions
        {
            ApplyTo = "ALL",
        },
    },
    OrderInformation = new OrderInformation49
    {
        AmountDetails = new AmountDetails48
        {
            Currency = "USD",
            BillingAmount = "11",
            SetupFee = "2",
        },
    },
};

try
{
    ApiResponse<UpdatePlanResponse> result = await plansController.UpdatePlanAsync(
        id,
        updatePlanRequest
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdatePlanException)
    {
       // TODO: Handle UpdatePlanException exception here
    }
    if (e is UpdatePlanException2Exception)
    {
       // TODO: Handle UpdatePlanException2Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`UpdatePlanException`](../../doc/models/update-plan-exception.md) |
| 502 | Unexpected system error or system timeout. | [`UpdatePlanException2Exception`](../../doc/models/update-plan-exception-2-exception.md) |


# Delete Plan

Delete a Plan is only allowed:

- plan status is in `DRAFT`
- plan status is in `ACTIVE`, and `INACTIVE` only allowed when no subscriptions attached to a plan in the lifetime of a plan

```csharp
DeletePlanAsync(
    string id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | Plan Id |

## Response Type

**200**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.DeletePlanResponse](../../doc/models/delete-plan-response.md).

## Example Usage

```csharp
string id = "id0";
try
{
    ApiResponse<DeletePlanResponse> result = await plansController.DeletePlanAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is DeletePlanException)
    {
       // TODO: Handle DeletePlanException exception here
    }
    if (e is DeletePlanException2Exception)
    {
       // TODO: Handle DeletePlanException2Exception exception here
    }
    if (e is DeletePlanException3Exception)
    {
       // TODO: Handle DeletePlanException3Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`DeletePlanException`](../../doc/models/delete-plan-exception.md) |
| 404 | Not found. | [`DeletePlanException2Exception`](../../doc/models/delete-plan-exception-2-exception.md) |
| 502 | Unexpected system error or system timeout. | [`DeletePlanException3Exception`](../../doc/models/delete-plan-exception-3-exception.md) |


# Activate Plan

Activate a Plan

```csharp
ActivatePlanAsync(
    string id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | Plan Id |

## Response Type

**200**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ActivateDeactivatePlanResponse](../../doc/models/activate-deactivate-plan-response.md).

## Example Usage

```csharp
string id = "id0";
try
{
    ApiResponse<ActivateDeactivatePlanResponse> result = await plansController.ActivatePlanAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ActivatePlanException)
    {
       // TODO: Handle ActivatePlanException exception here
    }
    if (e is ActivatePlanException2Exception)
    {
       // TODO: Handle ActivatePlanException2Exception exception here
    }
    if (e is ActivatePlanException3Exception)
    {
       // TODO: Handle ActivatePlanException3Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ActivatePlanException`](../../doc/models/activate-plan-exception.md) |
| 404 | Not found. | [`ActivatePlanException2Exception`](../../doc/models/activate-plan-exception-2-exception.md) |
| 502 | Unexpected system error or system timeout. | [`ActivatePlanException3Exception`](../../doc/models/activate-plan-exception-3-exception.md) |


# Deactivate Plan

Deactivate a Plan

```csharp
DeactivatePlanAsync(
    string id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | Plan Id |

## Response Type

**200**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ActivateDeactivatePlanResponse](../../doc/models/activate-deactivate-plan-response.md).

## Example Usage

```csharp
string id = "id0";
try
{
    ApiResponse<ActivateDeactivatePlanResponse> result = await plansController.DeactivatePlanAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is DeactivatePlanException)
    {
       // TODO: Handle DeactivatePlanException exception here
    }
    if (e is DeactivatePlanException2Exception)
    {
       // TODO: Handle DeactivatePlanException2Exception exception here
    }
    if (e is DeactivatePlanException3Exception)
    {
       // TODO: Handle DeactivatePlanException3Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`DeactivatePlanException`](../../doc/models/deactivate-plan-exception.md) |
| 404 | Not found. | [`DeactivatePlanException2Exception`](../../doc/models/deactivate-plan-exception-2-exception.md) |
| 502 | Unexpected system error or system timeout. | [`DeactivatePlanException3Exception`](../../doc/models/deactivate-plan-exception-3-exception.md) |


# Get Plan Code

Get a Unique Plan Code

```csharp
GetPlanCodeAsync()
```

## Response Type

**200**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetPlanCodeResponse](../../doc/models/get-plan-code-response.md).

## Example Usage

```csharp
try
{
    ApiResponse<GetPlanCodeResponse> result = await plansController.GetPlanCodeAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetPlanCodeException)
    {
       // TODO: Handle GetPlanCodeException exception here
    }
    if (e is GetPlanCodeException2Exception)
    {
       // TODO: Handle GetPlanCodeException2Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`GetPlanCodeException`](../../doc/models/get-plan-code-exception.md) |
| 502 | Unexpected system error or system timeout. | [`GetPlanCodeException2Exception`](../../doc/models/get-plan-code-exception-2-exception.md) |

