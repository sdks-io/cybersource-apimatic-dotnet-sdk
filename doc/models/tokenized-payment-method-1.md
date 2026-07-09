
# Tokenized Payment Method 1

*This model accepts additional fields of type object.*

## Structure

`TokenizedPaymentMethod1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | The PayPal-generated ID for the token.<br><br>**Constraints**: *Maximum Length*: `255` |
| `Status` | `string` | Optional | The vault status.<br>Possible Values:<br><br>- `VAULTED`<br>- `CREATED`<br>- `APPROVED`<br><br>**Constraints**: *Maximum Length*: `255` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TokenizedPaymentMethod1 tokenizedPaymentMethod1 = new TokenizedPaymentMethod1
{
    Id = "id2",
    Status = "status4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

