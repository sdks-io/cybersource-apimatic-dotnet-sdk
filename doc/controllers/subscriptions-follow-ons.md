# Subscriptions Follow-Ons

```csharp
SubscriptionsFollowOnsController subscriptionsFollowOnsController = client.SubscriptionsFollowOnsController;
```

## Class Name

`SubscriptionsFollowOnsController`

## Methods

* [Get Follow on Subscription](../../doc/controllers/subscriptions-follow-ons.md#get-follow-on-subscription)
* [Create Follow on Subscription](../../doc/controllers/subscriptions-follow-ons.md#create-follow-on-subscription)


# Get Follow on Subscription

Get details of the Subscription being created based on the Request Id of an existing successful Transaction.

```csharp
GetFollowOnSubscriptionAsync(
    string requestId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestId` | `string` | Template, Required | Request Id of an existing successful Transaction |

## Response Type

**200**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetSubscriptionResponse1](../../doc/models/get-subscription-response-1.md).

## Example Usage

```csharp
string requestId = "requestId2";
try
{
    ApiResponse<GetSubscriptionResponse1> result = await subscriptionsFollowOnsController.GetFollowOnSubscriptionAsync(requestId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetFollowOnSubscriptionException)
    {
       // TODO: Handle GetFollowOnSubscriptionException exception here
    }
    if (e is GetFollowOnSubscriptionException2Exception)
    {
       // TODO: Handle GetFollowOnSubscriptionException2Exception exception here
    }
    if (e is GetFollowOnSubscriptionException3Exception)
    {
       // TODO: Handle GetFollowOnSubscriptionException3Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`GetFollowOnSubscriptionException`](../../doc/models/get-follow-on-subscription-exception.md) |
| 404 | Not found. | [`GetFollowOnSubscriptionException2Exception`](../../doc/models/get-follow-on-subscription-exception-2-exception.md) |
| 502 | Unexpected system error or system timeout. | [`GetFollowOnSubscriptionException3Exception`](../../doc/models/get-follow-on-subscription-exception-3-exception.md) |


# Create Follow on Subscription

Create a new Subscription based on the Request Id of an existing successful Transaction.

```csharp
CreateFollowOnSubscriptionAsync(
    string requestId,
    Models.CreateSubscriptionRequest1 createSubscriptionRequest)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestId` | `string` | Template, Required | Request Id of an existing successful Transaction |
| `createSubscriptionRequest` | [`CreateSubscriptionRequest1`](../../doc/models/create-subscription-request-1.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreateSubscriptionResponse](../../doc/models/create-subscription-response.md).

## Example Usage

```csharp
string requestId = "requestId2";
CreateSubscriptionRequest1 createSubscriptionRequest = new CreateSubscriptionRequest1
{
    ClientReferenceInformation = new ClientReferenceInformation3
    {
        Code = "FollowOn from 7216512479796378604957",
    },
    ProcessingInformation = new ProcessingInformation65
    {
        CommerceIndicator = "recurring",
        AuthorizationOptions = new RbsAuthorizationOptions
        {
            Initiator = new Initiator31
            {
                Type = "merchant",
            },
        },
    },
    SubscriptionInformation = new SubscriptionInformation
    {
        Name = "Subscription with PlanId",
        StartDate = "2024-08-01",
        PlanId = "6868912495476705603955",
    },
};

try
{
    ApiResponse<CreateSubscriptionResponse> result = await subscriptionsFollowOnsController.CreateFollowOnSubscriptionAsync(
        requestId,
        createSubscriptionRequest
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateFollowOnSubscriptionException)
    {
       // TODO: Handle CreateFollowOnSubscriptionException exception here
    }
    if (e is CreateFollowOnSubscriptionException2Exception)
    {
       // TODO: Handle CreateFollowOnSubscriptionException2Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`CreateFollowOnSubscriptionException`](../../doc/models/create-follow-on-subscription-exception.md) |
| 502 | Unexpected system error or system timeout. | [`CreateFollowOnSubscriptionException2Exception`](../../doc/models/create-follow-on-subscription-exception-2-exception.md) |

