
# Method 12

*This model accepts additional fields of type object.*

## Structure

`Method12`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional | The payment channel that facilitates the transactions. This parameter can be used if the payment channels are listed on the merchant’s site, and the payment channel is known.<br><br>Possible Values:<br><br>#### Via PPRO<br><br>- `alfaVa`<br>- `kredivo`<br>- `consumerBarCode`<br>- `merchantQrCode`<br>- `dokuWallet` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Method12 method12 = new Method12
{
    Type = "type2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

