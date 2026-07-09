# Report Subscriptions

```csharp
ReportSubscriptionsController reportSubscriptionsController = client.ReportSubscriptionsController;
```

## Class Name

`ReportSubscriptionsController`

## Methods

* [Get All Subscriptions](../../doc/controllers/report-subscriptions.md#get-all-subscriptions)
* [Create Subscription](../../doc/controllers/report-subscriptions.md#create-subscription)
* [Get Subscription](../../doc/controllers/report-subscriptions.md#get-subscription)
* [Delete Subscription](../../doc/controllers/report-subscriptions.md#delete-subscription)
* [Create Standard or Classic Subscription](../../doc/controllers/report-subscriptions.md#create-standard-or-classic-subscription)


# Get All Subscriptions

View a summary of all report subscriptions.

```csharp
GetAllSubscriptionsAsync(
    string organizationId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `organizationId` | `string` | Query, Optional | Valid Organization Id<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32`, *Pattern*: `[a-zA-Z0-9-_]+` |

## Response Type

**200**: Ok

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ReportingV3ReportSubscriptionsGet200Response](../../doc/models/reporting-v3-report-subscriptions-get-200-response.md).

## Example Usage

```csharp
try
{
    ApiResponse<ReportingV3ReportSubscriptionsGet200Response> result = await reportSubscriptionsController.GetAllSubscriptionsAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ReportingV3ReportSubscriptionsGet400ResponseException)
    {
       // TODO: Handle ReportingV3ReportSubscriptionsGet400ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request | [`ReportingV3ReportSubscriptionsGet400ResponseException`](../../doc/models/reporting-v3-report-subscriptions-get-400-response-exception.md) |
| 404 | Subscriptions not found | `ApiException` |


# Create Subscription

Create a report subscription for your organization. The report name must be unique.

```csharp
CreateSubscriptionAsync(
    Models.CreateReportSubscriptionRequest createReportSubscriptionRequest,
    string organizationId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `createReportSubscriptionRequest` | [`CreateReportSubscriptionRequest`](../../doc/models/create-report-subscription-request.md) | Body, Required | Report subscription request payload |
| `organizationId` | `string` | Query, Optional | Valid Organization Id<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32`, *Pattern*: `[a-zA-Z0-9-_]+` |

## Response Type

**200**: Ok

`Task`

## Example Usage

```csharp
CreateReportSubscriptionRequest createReportSubscriptionRequest = new CreateReportSubscriptionRequest
{
    ReportDefinitionName = "TransactionDetailReportClass",
    ReportFields = new List<string>
    {
        "Request.RequestID",
        "Request.TransactionDate",
        "Request.MerchantID",
    },
    ReportMimeType = "application/xml",
    ReportFrequency = "DAILY",
    ReportName = "My Daily Subscription",
    Timezone = "America/Chicago",
    StartTime = "0900",
    OrganizationId = "Merchant 1",
    ReportFilters = new Dictionary<string, object>
    {
        ["Application.Name"] = ApiHelper.JsonDeserialize<object>("[\"ics_auth\",\"ics_bill\"]"),
    },
    GroupName = "CEMEA Group",
};

try
{
    await reportSubscriptionsController.CreateSubscriptionAsync(createReportSubscriptionRequest);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateSubscriptionException3Exception)
    {
       // TODO: Handle CreateSubscriptionException3Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request | [`CreateSubscriptionException3Exception`](../../doc/models/create-subscription-exception-3-exception.md) |


# Get Subscription

View the details of a report subscription, such as the report format or report frequency, using the report’s unique name.

```csharp
GetSubscriptionAsync(
    string reportName,
    string organizationId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reportName` | `string` | Template, Required | Name of the Report to Retrieve<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `80`, *Pattern*: `[a-zA-Z0-9-_+]+` |
| `organizationId` | `string` | Query, Optional | Valid Organization Id<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32`, *Pattern*: `[a-zA-Z0-9-_]+` |

## Response Type

**200**: Ok

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ReportingV3ReportsSubscriptionsNameGet200Response](../../doc/models/reporting-v3-reports-subscriptions-name-get-200-response.md).

## Example Usage

```csharp
string reportName = "reportName0";
try
{
    ApiResponse<ReportingV3ReportsSubscriptionsNameGet200Response> result = await reportSubscriptionsController.GetSubscriptionAsync(reportName);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ReportingV3ReportSubscriptionsNameGet400ResponseException)
    {
       // TODO: Handle ReportingV3ReportSubscriptionsNameGet400ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request | [`ReportingV3ReportSubscriptionsNameGet400ResponseException`](../../doc/models/reporting-v3-report-subscriptions-name-get-400-response-exception.md) |
| 404 | Subscription not found | `ApiException` |


# Delete Subscription

Delete a report subscription for your organization. You must know the unique name of the report you want to delete.

```csharp
DeleteSubscriptionAsync(
    string reportName,
    string organizationId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reportName` | `string` | Template, Required | Name of the Report to Delete<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `80`, *Pattern*: `[a-zA-Z0-9-_+]+` |
| `organizationId` | `string` | Query, Optional | Valid Organization Id<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32`, *Pattern*: `[a-zA-Z0-9-_]+` |

## Response Type

**200**: Ok

`Task`

## Example Usage

```csharp
string reportName = "reportName0";
try
{
    await reportSubscriptionsController.DeleteSubscriptionAsync(reportName);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ReportingV3ReportSubscriptionsNameDelete400ResponseException)
    {
       // TODO: Handle ReportingV3ReportSubscriptionsNameDelete400ResponseException exception here
    }
    if (e is ReportingV3ReportSubscriptionsnameDelete404ResponseException)
    {
       // TODO: Handle ReportingV3ReportSubscriptionsnameDelete404ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request | [`ReportingV3ReportSubscriptionsNameDelete400ResponseException`](../../doc/models/reporting-v3-report-subscriptions-name-delete-400-response-exception.md) |
| 404 | Subscription not found | [`ReportingV3ReportSubscriptionsnameDelete404ResponseException`](../../doc/models/reporting-v3-report-subscriptionsname-delete-404-response-exception.md) |


# Create Standard or Classic Subscription

Create or update an already existing classic or standard subscription.

```csharp
CreateStandardOrClassicSubscriptionAsync(
    Models.PredefinedSubscriptionRequestBean predefinedSubscriptionRequestBean,
    string organizationId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `predefinedSubscriptionRequestBean` | [`PredefinedSubscriptionRequestBean`](../../doc/models/predefined-subscription-request-bean.md) | Body, Required | Report subscription request payload |
| `organizationId` | `string` | Query, Optional | Valid Organization Id<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32`, *Pattern*: `[a-zA-Z0-9-_]+` |

## Response Type

**200**: Ok

`Task`

## Example Usage

```csharp
PredefinedSubscriptionRequestBean predefinedSubscriptionRequestBean = new PredefinedSubscriptionRequestBean
{
    ReportDefinitionName = "TransactionDetailReportClass",
    SubscriptionType = "subscriptionType0",
    ReportName = "TransactionDetailReport_Daily_Classic",
    ReportMimeType = "application/xml",
    ReportFrequency = "DAILY",
    Timezone = "America/Los_Angeles",
    StartTime = "0900",
    SubscriptionStatus = "ACTIVE",
};

try
{
    await reportSubscriptionsController.CreateStandardOrClassicSubscriptionAsync(predefinedSubscriptionRequestBean);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateStandardOrClassicSubscriptionException)
    {
       // TODO: Handle CreateStandardOrClassicSubscriptionException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request | [`CreateStandardOrClassicSubscriptionException`](../../doc/models/create-standard-or-classic-subscription-exception.md) |

