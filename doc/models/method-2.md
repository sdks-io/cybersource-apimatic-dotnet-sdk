
# Method 2

*This model accepts additional fields of type object.*

## Structure

`Method2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | A Payment Type is enabled through a Method. Examples: Visa, Master Card, ApplePay, iDeal, 7Eleven, alfamart, bofaPayByBank, payToPayByBank, etc<br><br>For Japan Payment Processing Valid Values:<br><br>- 1 Banking Data<br>- 2 Authorization Data<br><br>#### Via KCP<br><br>- `KCP` : Local Card, Bank Transfer and Carrier Billing.<br>- `PAYCO`<br>- `KAKAOPAY`<br>- `NAVERPAY` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Method2 method2 = new Method2
{
    Name = "name6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

