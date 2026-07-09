
# Issuer 4

*This model accepts additional fields of type object.*

## Structure

`Issuer4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentAccountReference` | `string` | Optional, Read-only | This reference number serves as a link to the cardholder account and to all transactions for that account.<br><br>**Constraints**: *Maximum Length*: `32` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Issuer4 issuer4 = new Issuer4
{
    PaymentAccountReference = "paymentAccountReference2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

