
# Payment Type 23

*This model accepts additional fields of type object.*

## Structure

`PaymentType23`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional | Indicates the payment type used in this payment transaction. Example: credit card, check |
| `Method` | `string` | Optional | Indicates the payment method used in this payment transaction. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentType23 paymentType23 = new PaymentType23
{
    Type = "type6",
    Method = "method2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

