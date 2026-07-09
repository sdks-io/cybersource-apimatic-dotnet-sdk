
# Partner 35

*This model accepts additional fields of type object.*

## Structure

`Partner35`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OriginalTransactionId` | `string` | Optional | Value that links the previous transaction to the current follow-on request. This value is assigned by the client<br>software that is installed on the POS terminal, which makes it available to the terminal’s software and to<br>CyberSource. Therefore, you can use this value to reconcile transactions between CyberSource and the terminal’s<br>software.<br><br>CyberSource does not forward this value to the processor. Instead, the value is forwarded to the CyberSource<br>reporting functionality.<br><br>This field is supported only on American Express Direct, FDC Nashville Global, and SIX.<br><br>**Constraints**: *Maximum Length*: `32` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Partner35 partner35 = new Partner35
{
    OriginalTransactionId = "originalTransactionId0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

