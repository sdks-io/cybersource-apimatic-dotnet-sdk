# Purchase and Refund Details

```csharp
PurchaseAndRefundDetailsController purchaseAndRefundDetailsController = client.PurchaseAndRefundDetailsController;
```

## Class Name

`PurchaseAndRefundDetailsController`


# Get Purchase and Refund Details

Download the Purchase and Refund Details report. This report report includes all purchases and refund transactions, as well as all activities related to transactions resulting in an adjustment to the net proceeds.

```csharp
GetPurchaseAndRefundDetailsAsync(
    DateTime startTime,
    DateTime endTime,
    string organizationId = null,
    string paymentSubtype = "ALL",
    string viewBy = "requestDate",
    string groupName = null,
    int? offset = null,
    int? limit = 2000)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `startTime` | `DateTime` | Query, Required | Valid report Start Time in **ISO 8601 format**<br>Please refer the following link to know more about ISO 8601 format.[Rfc Date Format](https://xml2rfc.tools.ietf.org/public/rfc/html/rfc3339.html#anchor14)<br><br>**Example date format:**<br><br>- yyyy-MM-dd'T'HH:mm:ss.SSSZ (e.g. 2018-01-01T00:00:00.000Z) |
| `endTime` | `DateTime` | Query, Required | Valid report End Time in **ISO 8601 format**<br>Please refer the following link to know more about ISO 8601 format.[Rfc Date Format](https://xml2rfc.tools.ietf.org/public/rfc/html/rfc3339.html#anchor14)<br><br>**Example date format:**<br><br>- yyyy-MM-dd'T'HH:mm:ss.SSSZ (e.g. 2018-01-01T00:00:00.000Z) |
| `organizationId` | `string` | Query, Optional | Valid Organization Id<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32`, *Pattern*: `[a-zA-Z0-9-_]+` |
| `paymentSubtype` | `string` | Query, Optional | Payment Subtypes.<br><br>- **ALL**:  All Payment Subtypes<br>- **VI** :  Visa<br>- **MC** :  Master Card<br>- **AX** :  American Express<br>- **DI** :  Discover<br>- **DP** :  Pinless Debit<br><br>**Default**: `"ALL"` |
| `viewBy` | `string` | Query, Optional | View results by Request Date or Submission Date.<br><br>- **requestDate** : Request Date<br>- **submissionDate**: Submission Date<br><br>**Default**: `"requestDate"` |
| `groupName` | `string` | Query, Optional | Valid CyberSource Group Name.User can define groups using CBAPI and Group Management Module in EBC2. Groups are collection of organizationIds |
| `offset` | `int?` | Query, Optional | Offset of the Purchase and Refund Results. |
| `limit` | `int?` | Query, Optional | Results count per page. Range(1-2000)<br><br>**Default**: `2000`<br><br>**Constraints**: `>= 1`, `<= 2000` |

## Response Type

**200**: Ok

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ReportingV3PurchaseRefundDetailsGet200Response](../../doc/models/reporting-v3-purchase-refund-details-get-200-response.md).

## Example Usage

```csharp
DateTime startTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind);
DateTime endTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind);
string paymentSubtype = "ALL";
string viewBy = "requestDate";
int? limit = 2000;
try
{
    ApiResponse<ReportingV3PurchaseRefundDetailsGet200Response> result = await purchaseAndRefundDetailsController.GetPurchaseAndRefundDetailsAsync(
        startTime,
        endTime,
        null,
        paymentSubtype,
        viewBy,
        null,
        null,
        limit
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ReportingV3PurchaseRefundDetailsGet400ResponseException)
    {
       // TODO: Handle ReportingV3PurchaseRefundDetailsGet400ResponseException exception here
    }
    if (e is ReportingV3PurchaseRefundDetailsGet401ResponseException)
    {
       // TODO: Handle ReportingV3PurchaseRefundDetailsGet401ResponseException exception here
    }
    if (e is ReportingV3PurchaseRefundDetailsGet404ResponseException)
    {
       // TODO: Handle ReportingV3PurchaseRefundDetailsGet404ResponseException exception here
    }
    if (e is ReportingV3PurchaseRefundDetailsGet500ResponseException)
    {
       // TODO: Handle ReportingV3PurchaseRefundDetailsGet500ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request | [`ReportingV3PurchaseRefundDetailsGet400ResponseException`](../../doc/models/reporting-v3-purchase-refund-details-get-400-response-exception.md) |
| 401 | Unauthorized | [`ReportingV3PurchaseRefundDetailsGet401ResponseException`](../../doc/models/reporting-v3-purchase-refund-details-get-401-response-exception.md) |
| 404 | Report not found | [`ReportingV3PurchaseRefundDetailsGet404ResponseException`](../../doc/models/reporting-v3-purchase-refund-details-get-404-response-exception.md) |
| 500 | Internal Server Error | [`ReportingV3PurchaseRefundDetailsGet500ResponseException`](../../doc/models/reporting-v3-purchase-refund-details-get-500-response-exception.md) |

