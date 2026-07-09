
# Card Verification 1

*This model accepts additional fields of type object.*

## Structure

`CardVerification1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ResultCode` | `string` | Optional | CVN result code.<br><br>**Constraints**: *Maximum Length*: `1` |
| `ResultCodeRaw` | `string` | Optional | CVN result code sent directly from the processor. Returned only when the processor returns this value.<br><br>**Important** Do not use this field to evaluate the result of card verification. Use for debugging purposes only.<br><br>**Constraints**: *Maximum Length*: `10` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

CardVerification1 cardVerification1 = new CardVerification1
{
    ResultCode = "resultCode0",
    ResultCodeRaw = "resultCodeRaw8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

