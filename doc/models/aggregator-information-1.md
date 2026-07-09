
# Aggregator Information 1

*This model accepts additional fields of type object.*

## Structure

`AggregatorInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AggregatorId` | `string` | Optional | Value that identifies you as a payment aggregator. Get this value from the<br>processor.<br><br>#### CyberSource through VisaNet<br><br>The value for this field corresponds to the following data in the TC 33 capture file5:<br><br>- Record: CP01 TCR6<br>- Position: 95-105<br>- Field: Payment Facilitator ID<br><br>This field is supported for Visa, Mastercard and Discover Transactions.<br><br>**FDC Compass**\<br>This value must consist of uppercase characters.<br><br>**Constraints**: *Maximum Length*: `20` |
| `Name` | `string` | Optional | Your payment aggregator business name.<br><br>**American Express Direct**\<br>The maximum length of the aggregator name depends on the length of the sub-merchant name. The combined length for both values must not exceed 36 characters.\<br><br>#### CyberSource through VisaNet<br><br>With American Express, the maximum length of the aggregator name depends on the length of the sub-merchant name. The combined length for both values must not exceed 36 characters. The value for this field does not map to the TC 33 capture file5.<br><br>**FDC Compass**\<br>This value must consist of uppercase characters.<br><br>**Constraints**: *Maximum Length*: `37` |
| `SubMerchant` | [`SubMerchant1`](../../doc/models/sub-merchant-1.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AggregatorInformation1 aggregatorInformation1 = new AggregatorInformation1
{
    AggregatorId = "aggregatorId4",
    Name = "name8",
    SubMerchant = new SubMerchant1
    {
        Name = "name6",
        Address1 = "address16",
        Locality = "locality4",
        AdministrativeArea = "administrativeArea2",
        PostalCode = "postalCode2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

