
# Instrument Identifier 34

*This model accepts additional fields of type object.*

## Structure

`InstrumentIdentifier34`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | Unique identifier for the Instrument Identifier token used in the transaction. When you use this in the request, the card number field becomes optional. Conditional: this field is only required if card number is not sent in through `senderInformation.paymentInformation.card.number`.<br><br>For more information on TMS, please see our originator-facing documentation.<br><br>Conditional: this field is only required if card number is **not** sent in through `senderInformation.paymentInformation.card.number`.<br><br>**Constraints**: *Maximum Length*: `32` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

InstrumentIdentifier34 instrumentIdentifier34 = new InstrumentIdentifier34
{
    Id = "id6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

