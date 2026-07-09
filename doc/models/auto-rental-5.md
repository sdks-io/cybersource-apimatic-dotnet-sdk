
# Auto Rental 5

*This model accepts additional fields of type object.*

## Structure

`AutoRental5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CompanyName` | `string` | Optional | Merchant to send their auto rental company name<br><br>**Constraints**: *Maximum Length*: `50` |
| `AffiliateName` | `string` | Optional | When merchant wants to send the affiliate name.<br><br>**Constraints**: *Maximum Length*: `50` |
| `RentalAddress` | [`RentalAddress`](../../doc/models/rental-address.md) | Optional | - |
| `ReturnAddress` | [`ReturnAddress`](../../doc/models/return-address.md) | Optional | - |
| `ReturnDateTime` | `string` | Optional | Date/time the auto was returned to the rental agency.<br>Format: `yyyy-MM-dd HH-mm-ss z`<br>This field is supported for Visa, MasterCard, and American Express.<br><br>**Constraints**: *Maximum Length*: `21` |
| `RentalDateTime` | `string` | Optional | Date/time the auto was picked up from the rental agency.<br>Format: `yyyy-MM-dd HH-mm-ss z`<br>This field is supported for Visa, MasterCard, and American Express.<br><br>**Constraints**: *Maximum Length*: `21` |
| `CustomerName` | `string` | Optional | Name of the individual making the rental agreement.<br><br>Valid data lengths by card:<br><br>\|Card Specific Validation\|VISA\|MasterCard\|Discover\|AMEX\|<br>\|--- \|--- \|--- \|--- \|<br>\| Filed Length\| 40\| 40\| 29\| 26\|<br>\| Field Type\| AN\| ANS\| AN\| AN\|<br>\| M/O/C\| O\| M\| M\| M\|<br><br>**Constraints**: *Maximum Length*: `40` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AutoRental5 autoRental5 = new AutoRental5
{
    CompanyName = "companyName0",
    AffiliateName = "affiliateName2",
    RentalAddress = new RentalAddress
    {
        City = "city6",
        State = "state0",
        Country = "country8",
        LocationId = "locationId6",
        Address1 = "address12",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ReturnAddress = new ReturnAddress
    {
        City = "city0",
        State = "state4",
        Country = "country4",
        LocationId = "locationId2",
        Address1 = "address12",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ReturnDateTime = "returnDateTime0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

