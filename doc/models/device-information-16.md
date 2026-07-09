
# Device Information 16

*This model accepts additional fields of type object.*

## Structure

`DeviceInformation16`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IpAddress` | `string` | Optional | IP address of the customer.<br><br>#### Used by<br><br>**Authorization, Capture, and Credit**<br>Optional field.<br><br>**Constraints**: *Maximum Length*: `45` |
| `NetworkIpAddress` | `string` | Optional | Network IP address of the customer (for example, 10.1.27). A network IP address includes up to 256 IP addresses.<br><br>**Constraints**: *Maximum Length*: `11` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

DeviceInformation16 deviceInformation16 = new DeviceInformation16
{
    IpAddress = "ipAddress2",
    NetworkIpAddress = "networkIpAddress8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

