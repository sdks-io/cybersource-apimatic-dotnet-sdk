
# Account 9

*This model accepts additional fields of type object.*

## Structure

`Account9`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Number` | `string` | Optional | Customer’s bank account number.<br><br>#### BACS<br><br>Required for Create Mandate, Import Mandate, and Update Mandate<br><br>**Constraints**: *Maximum Length*: `30` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Account9 account9 = new Account9
{
    Number = "number0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

