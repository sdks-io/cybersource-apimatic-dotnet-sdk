
# Payment Instrument 1

*This model accepts additional fields of type object.*

## Structure

`PaymentInstrument1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Default` | `bool?` | Optional | Flag that specifies if the Payment Instrument should be made the Customers default.<br>Possible values:<br><br>- true<br>- false : (default)<br><br>**Default**: `false` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentInstrument1 paymentInstrument1 = new PaymentInstrument1
{
    MDefault = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

