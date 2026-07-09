
# Fee and Funding Detail

Fee Funding Section

*This model accepts additional fields of type object.*

## Structure

`FeeAndFundingDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RequestId` | `string` | Optional | An unique identification number assigned by CyberSource to identify the submitted request.<br><br>**Constraints**: *Maximum Length*: `26` |
| `InterchangePerItemFee` | `string` | Optional | interchange Per Item Fee |
| `InterchangeDescription` | `string` | Optional | interchange Description |
| `InterchangePercentage` | `string` | Optional | interchange Percentage |
| `InterchangePercentageAmount` | `string` | Optional | interchange Percentage Amount |
| `DiscountPercentage` | `string` | Optional | Discount Percentage |
| `DiscountAmount` | `string` | Optional | Discount Amount |
| `DiscountPerItemFee` | `string` | Optional | Discount Per Item Fee |
| `TotalFee` | `string` | Optional | Total Fee |
| `FeeCurrency` | `string` | Optional | Fee Currency |
| `DuesAssessments` | `string` | Optional | Dues Assessments |
| `FundingAmount` | `string` | Optional | Funding Amount |
| `FundingCurrency` | `string` | Optional | Funding Currency (ISO 4217) |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

FeeAndFundingDetail feeAndFundingDetail = new FeeAndFundingDetail
{
    RequestId = "12345678901234567890123456",
    InterchangePerItemFee = "2.7",
    InterchangeDescription = "Visa International Assessments (Enhanced)",
    InterchangePercentage = "0.25",
    InterchangePercentageAmount = "-3.7500",
    DiscountPercentage = "2.39",
    DiscountAmount = "0.429",
    DiscountPerItemFee = "0.002",
    TotalFee = "0.429",
    FeeCurrency = "1",
    DuesAssessments = "0",
    FundingAmount = "2.50",
    FundingCurrency = "USD",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

