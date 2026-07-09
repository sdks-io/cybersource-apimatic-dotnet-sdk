
# Device Information 14

*This model accepts additional fields of type object.*

## Structure

`DeviceInformation14`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IpAddress` | `string` | Optional | IP address of the customer.<br><br>#### Used by<br><br>**Authorization, Capture, and Credit**<br>Optional field.<br><br>**Constraints**: *Maximum Length*: `45` |
| `RawData` | [`List<RawDatum>`](../../doc/models/raw-datum.md) | Optional | - |
| `HttpAcceptBrowserValue` | `string` | Optional | Value of the Accept header sent by the customer’s web browser.<br>**Note** If the customer’s browser provides a value, you must include it in your request.<br><br>**Constraints**: *Maximum Length*: `255` |
| `HttpAcceptContent` | `string` | Required | The exact content of the HTTP accept header.<br><br>**Constraints**: *Maximum Length*: `256` |
| `HttpBrowserLanguage` | `string` | Required | Value represents the browser language as defined in IETF BCP47.<br>Example:en-US, refer  https://en.wikipedia.org/wiki/IETF_language_tag for more details.<br><br>**Constraints**: *Maximum Length*: `8` |
| `HttpBrowserJavaEnabled` | `bool` | Required | A Boolean value that represents the ability of the cardholder browser to execute Java.<br>Value is returned from the navigator.javaEnabled property. Possible Values:True/False |
| `HttpBrowserJavaScriptEnabled` | `bool?` | Optional | A Boolean value that represents the ability of the cardholder browser to execute JavaScript. Possible Values:True/False.<br>**Note**: Merchants should be able to know the values from fingerprint details of cardholder's browser. |
| `HttpBrowserColorDepth` | `string` | Required | Value represents the bit depth of the color palette for displaying images, in bits per pixel.<br>Example : 24, refer https://en.wikipedia.org/wiki/Color_depth for more details<br><br>**Constraints**: *Maximum Length*: `2` |
| `HttpBrowserScreenHeight` | `string` | Required | Total height of the Cardholder's scree in pixels, example: 864.<br><br>**Constraints**: *Maximum Length*: `6` |
| `HttpBrowserScreenWidth` | `string` | Required | Total width of the cardholder's screen in pixels. Example: 1536.<br><br>**Constraints**: *Maximum Length*: `6` |
| `HttpBrowserTimeDifference` | `string` | Required | Time difference between UTC time and the cardholder browser local time, in minutes, Example:300<br><br>**Constraints**: *Maximum Length*: `5` |
| `UserAgentBrowserValue` | `string` | Required | Value of the User-Agent header sent by the customer’s web browser.<br>Note If the customer’s browser provides a value, you must include it in your request.<br><br>**Constraints**: *Maximum Length*: `255` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

DeviceInformation14 deviceInformation14 = new DeviceInformation14
{
    HttpAcceptContent = "httpAcceptContent8",
    HttpBrowserLanguage = "httpBrowserLanguage6",
    HttpBrowserJavaEnabled = false,
    HttpBrowserColorDepth = "httpBrowserColorDepth2",
    HttpBrowserScreenHeight = "httpBrowserScreenHeight2",
    HttpBrowserScreenWidth = "httpBrowserScreenWidth4",
    HttpBrowserTimeDifference = "httpBrowserTimeDifference2",
    UserAgentBrowserValue = "userAgentBrowserValue8",
    IpAddress = "ipAddress0",
    RawData = new List<RawDatum>
    {
        new RawDatum
        {
            Data = "data6",
            Provider = "provider2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new RawDatum
        {
            Data = "data6",
            Provider = "provider2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new RawDatum
        {
            Data = "data6",
            Provider = "provider2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    HttpAcceptBrowserValue = "httpAcceptBrowserValue0",
    HttpBrowserJavaScriptEnabled = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

