
# Instrument Identifier 10

*This model accepts additional fields of type object.*

## Structure

`InstrumentIdentifier10`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | The Id of the Instrument Identifier linked to the Payment Instrument.<br><br>**Constraints**: *Minimum Length*: `12`, *Maximum Length*: `32` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

InstrumentIdentifier10 instrumentIdentifier10 = new InstrumentIdentifier10
{
    Id = "id6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

