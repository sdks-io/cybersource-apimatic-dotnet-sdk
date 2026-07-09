
# Travel Information 6

*This model accepts additional fields of type object.*

## Structure

`TravelInformation6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AutoRental` | [`AutoRental5`](../../doc/models/auto-rental-5.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TravelInformation6 travelInformation6 = new TravelInformation6
{
    AutoRental = new AutoRental5
    {
        CompanyName = "companyName2",
        AffiliateName = "affiliateName4",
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
        ReturnDateTime = "returnDateTime2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

