
# Report Definition

*This model accepts additional fields of type object.*

## Structure

`ReportDefinition`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional | - |
| `ReportDefinitionId` | `int?` | Optional | \| Id  \|         Definition Class          \|<br>\| --- \| --------------------------------- \|<br>\| 210 \| TransactionRequestClass           \|<br>\| 211 \| PaymentBatchDetailClass           \|<br>\| 212 \| ExceptionDetailClass              \|<br>\| 213 \| ProcessorSettlementDetailClass    \|<br>\| 214 \| ProcessorEventsDetailClass        \|<br>\| 215 \| FundingDetailClass                \|<br>\| 216 \| AgingDetailClass                  \|<br>\| 217 \| ChargebackAndRetrievalDetailClass \|<br>\| 218 \| DepositDetailClass                \|<br>\| 219 \| FeeDetailClass                    \|<br>\| 220 \| InvoiceSummaryClass               \|<br>\| 221 \| PayerAuthDetailClass              \|<br>\| 222 \| ConversionDetailClass             \|<br>\| 225 \| BillableTransactionsDetailClass   \|<br>\| 270 \| JPTransactionDetailClass          \|<br>\| 271 \| ServiceFeeDetailClass             \|<br>\| 310 \| GatewayTransactionRequestClass    \|<br>\| 400 \| DecisionManagerEventDetailClass   \|<br>\| 401 \| DecisionManagerDetailClass        \|<br>\| 410 \| FeeSummaryClass                   \|<br>\| 420 \| TaxCalculationClass               \|<br>\| 520 \| POSTerminalExceptionClass         \|<br>\| 620 \| SubscriptionDetailClass           \|<br>\| 630 \| StandardBillingDataPackageClass   \|<br>\| 706 \| StandardMonthlyFeeClass           \| |
| `ReportDefintionName` | `string` | Optional | - |
| `SupportedFormats` | `List<string>` | Optional | **Constraints**: *Unique Items Required* |
| `Description` | `string` | Optional | - |
| `DefaultSettings` | [`ReportDefinitionDefaultSettings`](../../doc/models/report-definition-default-settings.md) | Optional | - |
| `SubscriptionType` | `string` | Optional | 'The subscription type for which report definition is required. By default the type will be CUSTOM.'<br>Valid Values:<br><br>- CLASSIC<br>- CUSTOM<br>- STANDARD |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ReportDefinition reportDefinition = new ReportDefinition
{
    Type = "type8",
    ReportDefinitionId = 236,
    ReportDefintionName = "reportDefintionName8",
    SupportedFormats = new List<string>
    {
        "supportedFormats0",
        "supportedFormats1",
    },
    Description = "description8",
    SubscriptionType = "CLASSIC",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

