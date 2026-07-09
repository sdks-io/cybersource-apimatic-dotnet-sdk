
# Device Information 9

*This model accepts additional fields of type object.*

## Structure

`DeviceInformation9`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IpAddress` | `string` | Optional | IP address of the customer.<br><br>#### Used by<br><br>**Authorization, Capture, and Credit**<br>Optional field.<br><br>**Constraints**: *Maximum Length*: `45` |
| `DeviceType` | `string` | Optional | The device type at the client side.<br><br>**Constraints**: *Maximum Length*: `60` |
| `Id` | `string` | Optional | ../../../commons/definitions/device.yaml#/properties/id<br><br>**Constraints**: *Maximum Length*: `50` |
| `UserAgent` | `string` | Optional | Customer’s browser as identified from the HTTP header data. For example, `Mozilla` is the value that identifies<br>the Netscape browser.<br><br>**Constraints**: *Maximum Length*: `40` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

DeviceInformation9 deviceInformation9 = new DeviceInformation9
{
    IpAddress = "ipAddress2",
    DeviceType = "deviceType6",
    Id = "id2",
    UserAgent = "userAgent8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

