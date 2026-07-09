
# Processing Information 17

*This model accepts additional fields of type object.*

## Structure

`ProcessingInformation17`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentId` | `string` | Optional | This field is to accept the id of credit/capture in the body of the requests so the type of void can be identified and processed correctly.<br><br>**Constraints**: *Maximum Length*: `28` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ProcessingInformation17 processingInformation17 = new ProcessingInformation17
{
    PaymentId = "paymentId2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

