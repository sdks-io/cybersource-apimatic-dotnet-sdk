
# Aggregator Information

*This model accepts additional fields of type object.*

## Structure

`AggregatorInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AggregatorId` | `string` | Optional | Value that identifies you as a payment aggregator. Get this value from the<br>processor.<br><br>#### CyberSource through VisaNet<br><br>The value for this field corresponds to the following data in the TC 33 capture file5:<br><br>- Record: CP01 TCR6<br>- Position: 95-105<br>- Field: Payment Facilitator ID<br><br>This field is supported for Visa, Mastercard and Discover Transactions.<br><br>**FDC Compass**\<br>This value must consist of uppercase characters.<br><br>**Constraints**: *Maximum Length*: `20` |
| `Name` | `string` | Optional | Your payment aggregator business name.<br><br>**American Express Direct**\<br>The maximum length of the aggregator name depends on the length of the sub-merchant name. The combined length for both values must not exceed 36 characters.\<br><br>#### CyberSource through VisaNet<br><br>With American Express, the maximum length of the aggregator name depends on the length of the sub-merchant name. The combined length for both values must not exceed 36 characters. The value for this field does not map to the TC 33 capture file5.<br><br>**FDC Compass**\<br>This value must consist of uppercase characters.<br><br>**Constraints**: *Maximum Length*: `37` |
| `SubMerchant` | [`SubMerchant`](../../doc/models/sub-merchant.md) | Optional | - |
| `StreetAddress` | `string` | Optional | Acquirer street name.<br><br>**Constraints**: *Maximum Length*: `150` |
| `City` | `string` | Optional | Acquirer city.<br><br>**Constraints**: *Maximum Length*: `100` |
| `State` | `string` | Optional | Acquirer state.<br><br>**Constraints**: *Maximum Length*: `10` |
| `PostalCode` | `string` | Optional | Acquirer postal code.<br><br>**Constraints**: *Maximum Length*: `20` |
| `Country` | `string` | Optional | Acquirer country.<br><br>**Constraints**: *Maximum Length*: `10` |
| `ServiceProvidername` | `string` | Optional | Contains transfer service provider name.<br><br>**Constraints**: *Maximum Length*: `50` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AggregatorInformation aggregatorInformation = new AggregatorInformation
{
    AggregatorId = "aggregatorId6",
    Name = "name0",
    SubMerchant = new SubMerchant
    {
        CardAcceptorId = "cardAcceptorId0",
        Id = "id6",
        Name = "name6",
        Address1 = "address16",
        Locality = "locality4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    StreetAddress = "streetAddress0",
    City = "city0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

