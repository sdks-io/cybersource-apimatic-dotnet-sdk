
# Method 13

*This model accepts additional fields of type object.*

## Structure

`Method13`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | Identifier for the payment type.<br>Possible Values:<br><br>- SENTENIAL<br>- PAYPAL<br><br>#### SEPA/BACS<br><br>Required for mandates services<br><br>#### Paypal<br><br>Required for billing agreements |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Method13 method13 = new Method13
{
    Name = "name0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

