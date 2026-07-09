
# Device Information 3

*This model accepts additional fields of type object.*

## Structure

`DeviceInformation3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `HostName` | `string` | Optional | DNS resolved hostname from `ipAddress`.<br><br>**Constraints**: *Maximum Length*: `60` |
| `IpAddress` | `string` | Optional | IP address of the customer.<br><br>#### Used by<br><br>**Authorization, Capture, and Credit**<br>Optional field.<br><br>**Constraints**: *Maximum Length*: `45` |
| `UserAgent` | `string` | Optional | Customer’s browser as identified from the HTTP header data. For example, `Mozilla` is the value that identifies<br>the Netscape browser.<br><br>**Constraints**: *Maximum Length*: `40` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

DeviceInformation3 deviceInformation3 = new DeviceInformation3
{
    HostName = "hostName6",
    IpAddress = "ipAddress8",
    UserAgent = "userAgent4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

