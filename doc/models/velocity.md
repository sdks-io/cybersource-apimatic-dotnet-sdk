
# Velocity

*This model accepts additional fields of type object.*

## Structure

`Velocity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Morphing` | [`List<Morphing>`](../../doc/models/morphing.md) | Optional | List of information codes triggered by the order. These information codes were generated when you created the order and product velocity rules and are returned so that you can associate them with the rules.<br><br>Returned by scoring service. |
| `Address` | `List<string>` | Optional | **Constraints**: *Maximum Length*: `255` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

Velocity velocity = new Velocity
{
    Morphing = new List<Morphing>
    {
        new Morphing
        {
            Count = 234,
            FieldName = "fieldName4",
            InformationCode = "informationCode8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Morphing
        {
            Count = 234,
            FieldName = "fieldName4",
            InformationCode = "informationCode8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    Address = new List<string>
    {
        "address0",
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

