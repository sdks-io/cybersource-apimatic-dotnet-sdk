
# Customer 56

*This model accepts additional fields of type object.*

## Structure

`Customer56`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | Unique identifier for the Customer token used in the transaction. When you include this value in your request, many of the fields that are normally required become optional.<br><br>If you intend on using more than one token, please take note of the following conditions:<br><br>- In case a Customer token is accompanied by an Instrument Identifier token, the card number from the Instrument Identifier token will take precedence over the Customer token.<br>- The Customer token and the Payment Instrument token are mutually exclusive. If both are present, you will receive an error.<br><br>For more information on TMS, please see our originator-facing documentation.<br><br>Conditional: If the card and paymentInstrument object information is incomplete, this field becomes mandatory to retrieve missing information.<br><br>**Constraints**: *Maximum Length*: `32` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Customer56 customer56 = new Customer56
{
    Id = "id8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

