
# Hosted Payment Information

*This model accepts additional fields of type object.*

## Structure

`HostedPaymentInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `HostName` | `string` | Optional | The title of the hosted payment page, displayed in the browser’s tab. If<br>not set, defaults to the title set in the merchant configuration.<br><br>**Constraints**: *Maximum Length*: `255` |
| `IpAddress` | `string` | Optional | URL of the merchant’s logo to be displayed in Klarna’s hosted payment<br>page. If not set, defaults to the logo set in the merchant configuration.<br><br>**Constraints**: *Maximum Length*: `255` |
| `UserAgent` | [`UserAgent`](../../doc/models/user-agent.md) | Optional | The images to be used as background on Klarna’s payment page (the<br>image best matching the resolution will be used). This is a pass-through<br>field. Check Klarna’s documentation for more information about the correct<br>format. This value can also be set in the merchant configuration. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

HostedPaymentInformation hostedPaymentInformation = new HostedPaymentInformation
{
    HostName = "hostName4",
    IpAddress = "ipAddress0",
    UserAgent = new UserAgent
    {
        Url = "url0",
        Width = 200,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

