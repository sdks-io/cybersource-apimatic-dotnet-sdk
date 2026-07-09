
# Instrument Identifier 3

*This model accepts additional fields of type object.*

## Structure

`InstrumentIdentifier3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | Unique identifier for the Instrument Identifier token that was created as part of a bundled TOKEN_CREATE action.<br><br>**Constraints**: *Minimum Length*: `12`, *Maximum Length*: `32` |
| `State` | `string` | Optional | Issuers state for the card number.<br>Valid values:<br><br>- ACTIVE<br>- CLOSED : The account has been closed. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

InstrumentIdentifier3 instrumentIdentifier3 = new InstrumentIdentifier3
{
    Id = "id8",
    State = "state4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

