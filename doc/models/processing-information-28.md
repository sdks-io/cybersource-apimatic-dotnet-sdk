
# Processing Information 28

*This model accepts additional fields of type object.*

## Structure

`ProcessingInformation28`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ActionList` | `List<string>` | Optional | Array of actions (one or more) to be included in the tokenize request.<br><br>Possible Values:<br><br>- `TOKEN_CREATE`: Use this when you want to create a token from the card/bank data in your tokenize request. |
| `ActionTokenTypes` | `List<string>` | Optional | TMS tokens types you want to perform the action on.<br><br>Possible Values:<br><br>- customer<br>- paymentInstrument<br>- instrumentIdentifier<br>- shippingAddress<br>- tokenizedCard |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ProcessingInformation28 processingInformation28 = new ProcessingInformation28
{
    ActionList = new List<string>
    {
        "TOKEN_CREATE",
    },
    ActionTokenTypes = new List<string>
    {
        "customer",
        "paymentInstrument",
        "shippingAddress",
        "instrumentIdentifier",
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

