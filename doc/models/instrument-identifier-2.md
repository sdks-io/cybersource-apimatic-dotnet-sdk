
# Instrument Identifier 2

*This model accepts additional fields of type object.*

## Structure

`InstrumentIdentifier2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | Unique identifier for the Instrument Identifier token used in the transaction.<br>When you include this value in your request, many of the fields that can be supplied for an authorization or credit<br>become optional.<br><br>**Constraints**: *Minimum Length*: `12`, *Maximum Length*: `32` |
| `State` | `string` | Optional | Issuers state for the card number.<br>Valid values:<br><br>- ACTIVE<br>- CLOSED : The account has been closed. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

InstrumentIdentifier2 instrumentIdentifier2 = new InstrumentIdentifier2
{
    Id = "id8",
    State = "state4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

