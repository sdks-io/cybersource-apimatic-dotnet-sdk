
# Initiator 29

*This model accepts additional fields of type object.*

## Structure

`Initiator29`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional | #### Visa Platform Connect :<br><br>This API will contain a code that denotes whether the customer identification data belongs to the sender or the recipient.<br><br>The valid values are:<br>• S (Payer (sender))<br>• R (Payee (recipient))<br><br>**Constraints**: *Maximum Length*: `1` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Initiator29 initiator29 = new Initiator29
{
    Type = "type0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

