
# Agreement Information 10

*This model accepts additional fields of type object.*

## Structure

`AgreementInformation10`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Indicator` | `string` | Optional | Indicates whether the transaction is a billing<br>agreement. Possible values<br><br>- true<br>- false (default) |
| `Description` | `string` | Optional | Description of the billing agreement |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AgreementInformation10 agreementInformation10 = new AgreementInformation10
{
    Indicator = "indicator2",
    Description = "description2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

