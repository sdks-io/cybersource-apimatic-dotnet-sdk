
# Address 1

*This model accepts additional fields of type object.*

## Structure

`Address1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `WithApartment` | `string` | Optional | First line of the standardized address, including apartment information.<br><br>**Constraints**: *Maximum Length*: `255` |
| `WithoutApartment` | `string` | Optional | First line of the standardized address, without apartment information.<br>Returned for U.S. and Canadian addresses.<br><br>**Constraints**: *Maximum Length*: `255` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Address1 address1 = new Address1
{
    WithApartment = "withApartment0",
    WithoutApartment = "withoutApartment6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

