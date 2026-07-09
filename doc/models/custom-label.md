
# Custom Label

*This model accepts additional fields of type object.*

## Structure

`CustomLabel`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Key` | `string` | Optional | The invoice field key. Possible values:<br><br>- billTo<br>- invoiceNumber<br>- customerId<br>- companyName<br>- description<br>- shipping<br>- partialPayment<br>- discount<br>- tax |
| `MValue` | `string` | Optional | The new (overridden) field name<br><br>**Constraints**: *Maximum Length*: `25` |
| `Hidden` | `bool?` | Optional | Hides the specified field. This field is applicable for keys:<br><br>- customerId<br>- companyName<br>- description<br>- shipping<br>- partialPayment<br><br>**Default**: `false` |
| `HiddenForInvoice` | `bool?` | Optional | Hides the field at invoice level. This field is applicable for keys:<br><br>- discount<br>- tax<br><br>**Default**: `false` |
| `HiddenForItem` | `bool?` | Optional | Hides the field at invoice item level. This field is applicable for keys:<br><br>- discount<br>- tax<br><br>**Default**: `false` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

CustomLabel customLabel = new CustomLabel
{
    Key = "key0",
    MValue = "value2",
    Hidden = false,
    HiddenForInvoice = false,
    HiddenForItem = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

