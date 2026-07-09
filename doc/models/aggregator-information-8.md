
# Aggregator Information 8

*This model accepts additional fields of type object.*

## Structure

`AggregatorInformation8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AggregatorId` | `string` | Optional | Visa Direct(11 characters)  <br>Value that identifies you as a payment aggregator. Get this value from the processor.<br><br>**Constraints**: *Maximum Length*: `20` |
| `Name` | `string` | Optional | Visa Direct(25 characters)  <br>Your payment aggregator business name. This field is conditionally required when aggregator id is present.<br><br>**Constraints**: *Maximum Length*: `37` |
| `SubMerchant` | [`SubMerchant8`](../../doc/models/sub-merchant-8.md) | Optional | - |
| `City` | `string` | Optional | Aggregator city.<br><br>**Constraints**: *Maximum Length*: `100` |
| `Country` | `string` | Optional | Aggregator country.<br><br>**Constraints**: *Pattern*: `^(\s{0,2}\|.{2})$` |
| `PostalCode` | `string` | Optional | Aggregator postal code.<br><br>**Constraints**: *Maximum Length*: `20` |
| `State` | `string` | Optional | Aggregator state.<br><br>**Constraints**: *Maximum Length*: `10` |
| `StreetAddress` | `string` | Optional | Aggregator street name.<br><br>**Constraints**: *Maximum Length*: `150` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AggregatorInformation8 aggregatorInformation8 = new AggregatorInformation8
{
    AggregatorId = "aggregatorId4",
    Name = "name0",
    SubMerchant = new SubMerchant8
    {
        Id = "id6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    City = "city0",
    Country = "country4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

