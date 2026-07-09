
# Aggregator Information 7

*This model accepts additional fields of type object.*

## Structure

`AggregatorInformation7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AggregatorId` | `string` | Optional | Value that identifies you as a payment aggregator. Get this value from the processor.<br><br>**Constraints**: *Maximum Length*: `20` |
| `Name` | `string` | Optional | Your payment aggregator business name. This field is conditionally required when aggregator id is present.<br><br>**Constraints**: *Maximum Length*: `37` |
| `IndependentSalesOrganizationId` | `string` | Optional | Independent sales organization ID.<br>This field is only used for Mastercard transactions submitted through PPGS.<br><br>**Constraints**: *Maximum Length*: `11` |
| `SubMerchant` | [`SubMerchant7`](../../doc/models/sub-merchant-7.md) | Optional | - |
| `StreetAddress` | `string` | Optional | Acquirer street name.<br><br>**Constraints**: *Maximum Length*: `150` |
| `City` | `string` | Optional | Acquirer city.<br><br>**Constraints**: *Maximum Length*: `100` |
| `State` | `string` | Optional | Acquirer state.<br><br>**Constraints**: *Maximum Length*: `10` |
| `PostalCode` | `string` | Optional | Acquirer postal code.<br><br>**Constraints**: *Maximum Length*: `20` |
| `Country` | `string` | Optional | Acquirer country.<br><br>**Constraints**: *Maximum Length*: `10` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AggregatorInformation7 aggregatorInformation7 = new AggregatorInformation7
{
    AggregatorId = "aggregatorId0",
    Name = "name4",
    IndependentSalesOrganizationId = "independentSalesOrganizationID6",
    SubMerchant = new SubMerchant7
    {
        Id = "id6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    StreetAddress = "streetAddress4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

