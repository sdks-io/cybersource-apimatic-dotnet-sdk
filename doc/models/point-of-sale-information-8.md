
# Point of Sale Information 8

*This model accepts additional fields of type object.*

## Structure

`PointOfSaleInformation8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Emv` | [`Emv6`](../../doc/models/emv-6.md) | Optional | - |
| `TerminalCategory` | `string` | Optional | Indicates the type of terminal.<br><br>Possible values:<br><br>- `AFD`: Automated Fuel Dispenser<br><br>**Constraints**: *Maximum Length*: `3` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PointOfSaleInformation8 pointOfSaleInformation8 = new PointOfSaleInformation8
{
    Emv = new Emv6
    {
        Tags = "tags4",
        Fallback = false,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    TerminalCategory = "terminalCategory0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

