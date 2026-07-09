
# Reason

Reason for deleting the network token.

*This model accepts additional fields of type object.*

## Structure

`Reason`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Optional | Reason code for deleting the network token.<br><br>Possible Values:<br><br>- FRAUD: Network token is being deleted due to fraud concerns.<br>- PAYMENT_METHOD_REMOVED: Network Token is being deleted because the payment method was removed.<br><br>Default: PAYMENT_METHOD_REMOVED |
| `Description` | `string` | Optional | Additional description providing context for the deletion reason.<br><br>**Constraints**: *Maximum Length*: `255` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Reason reason = new Reason
{
    Code = "code2",
    Description = "Customer requested removal of network token.",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

