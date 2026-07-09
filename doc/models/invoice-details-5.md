
# Invoice Details 5

*This model accepts additional fields of type object.*

## Structure

`InvoiceDetails5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Level3TransmissionStatus` | `string` | Optional | Indicates whether CyberSource sent the Level III information to the processor. The possible values are:<br><br>If your account is not enabled for Level III data or if you did not include the purchasing level field in your<br>request, CyberSource does not include the Level III data in the request sent to the processor.<br><br>Possible values:<br><br>- **Y** for true<br>- **N** for false |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

InvoiceDetails5 invoiceDetails5 = new InvoiceDetails5
{
    Level3TransmissionStatus = "level3TransmissionStatus8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

