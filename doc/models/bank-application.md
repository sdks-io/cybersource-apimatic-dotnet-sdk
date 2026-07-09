
# Bank Application

*This model accepts additional fields of type object.*

## Structure

`BankApplication`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional, Read-only | Bank application name. |
| `Address` | `string` | Optional, Read-only | Bank application address. (e.g. com.mybank.app) |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

BankApplication bankApplication = new BankApplication
{
    Name = "name4",
    Address = "address0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

