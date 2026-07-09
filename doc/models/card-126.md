
# Card 126

*This model accepts additional fields of type object.*

## Structure

`Card126`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Balance` | `string` | Optional | This field shows the available balance in the prepaid account.<br>Acquirers always receive the available balance in the transaction currency.<br><br>**Constraints**: *Maximum Length*: `12` |
| `Currency` | `string` | Optional | This field indicates the 3-letter [ISO Standard Currency Codes](http://apps.cybersource.com/library/documentation/sbc/quickref/currencies.pdf) for the card currency.<br><br>**Constraints**: *Maximum Length*: `3` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Card126 card126 = new Card126
{
    Balance = "balance2",
    Currency = "currency8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

