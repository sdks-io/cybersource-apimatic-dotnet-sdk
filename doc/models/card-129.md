
# Card 129

*This model accepts additional fields of type object.*

## Structure

`Card129`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Number` | `string` | Optional | The customer’s payment card number, also known as the Primary Account Number (PAN). You can also use this field<br>for encoded account numbers.<br><br>#### FDMS Nashville<br><br>Required. String (19)<br><br>#### GPX<br><br>Required if `pointOfSaleInformation.entryMode=keyed`. However, this field is optional if your account is configured<br>for relaxed requirements for address data and expiration date. **Important** It is your responsibility to determine<br>whether a field is required for the transaction you are requesting.<br><br>#### All other processors<br><br>Required if `pointOfSaleInformation.entryMode=keyed`. However, this field is optional if your account is configured<br>for relaxed requirements for address data and expiration date. **Important** It is your responsibility to determine<br>whether a field is required for the transaction you are requesting.<br><br>**Constraints**: *Maximum Length*: `20` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Card129 card129 = new Card129
{
    Number = "number8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

