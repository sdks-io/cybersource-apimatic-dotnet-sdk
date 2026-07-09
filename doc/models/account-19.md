
# Account 19

*This model accepts additional fields of type object.*

## Structure

`Account19`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Suffix` | `string` | Optional | Last four digits of the customer’s payment account number. |
| `Prefix` | `string` | Optional | Bank Identification Number (BIN). This is the initial four to six numbers on a credit card account number. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Account19 account19 = new Account19
{
    Suffix = "suffix8",
    Prefix = "prefix6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

