
# Device Information 7

*This model accepts additional fields of type object.*

## Structure

`DeviceInformation7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `HttpAcceptBrowserValue` | `string` | Optional | Value of the Accept header sent by the customer’s web browser.<br>**Note** If the customer’s browser provides a value, you must include it in your request.<br><br>**Constraints**: *Maximum Length*: `255` |
| `IpAddress` | `string` | Optional | IP address of the customer.<br><br>#### Used by<br><br>**Authorization, Capture, and Credit**<br>Optional field.<br><br>**Constraints**: *Maximum Length*: `45` |
| `UserAgentBrowserValue` | `string` | Optional | Value of the User-Agent header sent by the customer’s web browser.<br>Note If the customer’s browser provides a value, you must include it in your request.<br><br>**Constraints**: *Maximum Length*: `255` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

DeviceInformation7 deviceInformation7 = new DeviceInformation7
{
    HttpAcceptBrowserValue = "httpAcceptBrowserValue4",
    IpAddress = "ipAddress4",
    UserAgentBrowserValue = "userAgentBrowserValue8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

