
# Application Information 1

*This model accepts additional fields of type object.*

## Structure

`ApplicationInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ReasonCode` | `string` | Optional | Indicates the reason why a request succeeded or failed and possible action to take if a request fails.<br><br>For details, see the appendix of reason codes in the documentation for the relevant payment method. |
| `RCode` | `string` | Optional | Indicates whether the service request was successful.<br>Possible values:<br><br>- `-1`: An error occurred.<br>- `0`: The request was declined.<br>- `1`: The request was successful. |
| `RFlag` | `string` | Optional | One-word description of the result of the application. |
| `Applications` | [`List<Application1>`](../../doc/models/application-1.md) | Optional | - |
| `ReturnCode` | `int?` | Optional | The description for this field is not available. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ApplicationInformation1 applicationInformation1 = new ApplicationInformation1
{
    ReasonCode = "reasonCode2",
    RCode = "rCode8",
    RFlag = "rFlag2",
    Applications = new List<Application1>
    {
        new Application1
        {
            Name = "name8",
            ReasonCode = "reasonCode8",
            Status = "status0",
            Reason = "reason6",
            RCode = "rCode8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ReturnCode = 182,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

