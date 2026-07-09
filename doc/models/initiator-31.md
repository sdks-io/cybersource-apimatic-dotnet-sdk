
# Initiator 31

*This model accepts additional fields of type object.*

## Structure

`Initiator31`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional | > This field is ignored when you provide the `subscriptionInformation.originalTransactionId` or update the subscription.<br><br>This field indicates whether the transaction is a merchant-initiated transaction or customer-initiated transaction.<br><br>Valid values:<br><br>- **customer**<br>- **merchant** |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Initiator31 initiator31 = new Initiator31
{
    Type = "type4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

