
# Device Information 11

*This model accepts additional fields of type object.*

## Structure

`DeviceInformation11`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PlatformType` | `string` | Optional | Platform type.<br><br>Possible Values:<br><br>- iOS: iOS app<br>- ANDROID: Android app<br>- WINDOWS: Windows app<br>- WEB: Browser-based app |
| `IpAddress` | `string` | Optional | IP address of the customer.<br><br>**Constraints**: *Maximum Length*: `45`, *Pattern*: `[0-9A-Fa-f.]` |
| `HttpAcceptContent` | `string` | Optional | The exact content of the HTTP accept header.<br><br>**Constraints**: *Maximum Length*: `2048`, *Pattern*: `[A-Za-z0-9]+` |
| `HttpBrowserLanguage` | `string` | Optional | Value represents the browser language as defined in IETF BCP47.<br>Example:en-US, refer  https://en.wikipedia.org/wiki/IETF_language_tag for more details.<br><br>**Constraints**: *Maximum Length*: `8`, *Pattern*: `[A-Za-z0-9]+` |
| `HttpBrowserJavaEnabled` | `bool?` | Optional | A Boolean value that represents the ability of the cardholder browser to execute Java.<br>Value is returned from the navigator.javaEnabled property. Possible Values:True/False |
| `HttpBrowserJavaScriptEnabled` | `bool?` | Optional | A Boolean value that represents the ability of the cardholder browser to execute JavaScript. Possible Values:True/False.<br>**Note**: Merchants should be able to know the values from fingerprint details of cardholder's browser. |
| `HttpBrowserColorDepth` | `string` | Optional | Value represents the bit depth of the color palette for displaying images, in bits per pixel.<br>Example : 24, refer https://en.wikipedia.org/wiki/Color_depth for more details<br><br>**Constraints**: *Maximum Length*: `2`, *Pattern*: `[0-9]+` |
| `HttpBrowserScreenHeight` | `string` | Optional | Total height of the Cardholder's screen in pixels.<br><br>**Constraints**: *Maximum Length*: `6`, *Pattern*: `[0-9]+` |
| `HttpBrowserScreenWidth` | `string` | Optional | Total width of the cardholder's screen in pixels.<br><br>**Constraints**: *Maximum Length*: `6`, *Pattern*: `[0-9]+` |
| `HttpBrowserTimeDifference` | `string` | Optional | Time difference between UTC time and the cardholder browser local time, in minutes.<br><br>**Constraints**: *Maximum Length*: `5`, *Pattern*: `[0-9]+` |
| `UserAgentBrowserValue` | `string` | Optional | Value of the User-Agent header sent by the customer’s web browser.<br>Note If the customer’s browser provides a value, you must include it in your request.<br><br>**Constraints**: *Maximum Length*: `2048`, *Pattern*: `[A-Za-z0-9]+` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

DeviceInformation11 deviceInformation11 = new DeviceInformation11
{
    PlatformType = "WEB",
    IpAddress = "127.0.0.1",
    HttpAcceptContent = "text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7",
    HttpBrowserLanguage = "en-US",
    HttpBrowserJavaEnabled = false,
    HttpBrowserJavaScriptEnabled = true,
    HttpBrowserColorDepth = "24",
    HttpBrowserScreenHeight = "1080",
    HttpBrowserScreenWidth = "1920",
    HttpBrowserTimeDifference = "420",
    UserAgentBrowserValue = "Mozilla/5.0(WindowsNT10.0;Win64;x64)AppleWebKit/537.36(KHTML,likeGecko)Chrome/134.0.0.0Safari/537.36Edg/134.0.0.0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

