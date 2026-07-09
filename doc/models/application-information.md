
# Application Information

*This model accepts additional fields of type object.*

## Structure

`ApplicationInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `string` | Optional | The status of the submitted transaction. |
| `ReasonCode` | `string` | Optional | Indicates the reason why a request succeeded or failed and possible action to take if a request fails.<br><br>For details, see the appendix of reason codes in the documentation for the relevant payment method. |
| `RCode` | `string` | Optional | Indicates whether the service request was successful.<br>Possible values:<br><br>- `-1`: An error occurred.<br>- `0`: The request was declined.<br>- `1`: The request was successful. |
| `RFlag` | `string` | Optional | One-word description of the result of the application. |
| `Applications` | [`List<Application>`](../../doc/models/application.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ApplicationInformation applicationInformation = new ApplicationInformation
{
    Status = "status0",
    ReasonCode = "reasonCode2",
    RCode = "rCode2",
    RFlag = "rFlag2",
    Applications = new List<Application>
    {
        new Application
        {
            Name = "name8",
            Status = "status0",
            ReasonCode = "reasonCode8",
            RCode = "rCode8",
            RFlag = "rFlag8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Application
        {
            Name = "name8",
            Status = "status0",
            ReasonCode = "reasonCode8",
            RCode = "rCode8",
            RFlag = "rFlag8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

