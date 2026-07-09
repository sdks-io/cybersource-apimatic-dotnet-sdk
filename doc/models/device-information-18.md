
# Device Information 18

*This model accepts additional fields of type object.*

## Structure

`DeviceInformation18`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IpAddress` | `string` | Optional | IP address of the customer.<br><br>#### Used by<br><br>**Authorization, Capture, and Credit**<br>Optional field.<br><br>**Constraints**: *Maximum Length*: `45` |
| `HostName` | `string` | Optional | DNS resolved hostname from `ipAddress`.<br><br>**Constraints**: *Maximum Length*: `60` |
| `CookiesAccepted` | `string` | Optional | Whether the customer’s browser accepts cookies. This field can contain one of the following values:<br><br>- `yes`: The customer’s browser accepts cookies.<br>- `no`: The customer’s browser does not accept cookies. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

DeviceInformation18 deviceInformation18 = new DeviceInformation18
{
    IpAddress = "ipAddress6",
    HostName = "hostName8",
    CookiesAccepted = "cookiesAccepted6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

