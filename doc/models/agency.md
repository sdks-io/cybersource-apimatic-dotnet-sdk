
# Agency

*This model accepts additional fields of type object.*

## Structure

`Agency`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Optional | International Air Transport Association (IATA) code of travel agency that made the vehicle rental reservation.<br><br>**Constraints**: *Maximum Length*: `8` |
| `Name` | `string` | Optional | Name of travel agency that made the reservation.<br><br>**Constraints**: *Maximum Length*: `25` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Agency agency = new Agency
{
    Code = "code4",
    Name = "name6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

