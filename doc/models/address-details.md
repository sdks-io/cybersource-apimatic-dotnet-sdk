
# Address Details

*This model accepts additional fields of type object.*

## Structure

`AddressDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Address1` | `string` | Optional | **Constraints**: *Maximum Length*: `60` |
| `Address2` | `string` | Optional | **Constraints**: *Maximum Length*: `60` |
| `City` | `string` | Optional | **Constraints**: *Maximum Length*: `50` |
| `State` | `string` | Optional | - |
| `Country` | `string` | Optional | - |
| `PostalCode` | `string` | Optional | **Constraints**: *Maximum Length*: `10` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AddressDetails addressDetails = new AddressDetails
{
    Address1 = "address18",
    Address2 = "address22",
    City = "city0",
    State = "state4",
    Country = "country4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

