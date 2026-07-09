
# Generate Capture Context Request

This is a server-to-server API request to generate the capture context that can be used to initiate an instance of Microform on an acceptance page.   The capture context is a digitally signed JWT that provides authentication, one-time keys, and the target origin to the Microform Integration application.

*This model accepts additional fields of type object.*

## Structure

`GenerateCaptureContextRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientVersion` | `string` | Optional | Specify the version of Microform that you want to use. |
| `TargetOrigins` | `List<string>` | Optional | The [target origin](https://developer.mozilla.org/en-US/docs/Glossary/Origin) of the website on which you will be launching Microform is defined by the scheme (protocol), hostname (domain) and port number (if used).<br><br>You must use https://hostname (unless you use http://localhost)<br>Wildcards are NOT supported.  Ensure that subdomains are included.<br>Any valid top-level domain is supported (e.g. .com, .co.uk, .gov.br etc)<br><br>Examples:<br><br>- https://example.com<br>- https://subdomain.example.com<br>- https://example.com:8080<br><br><br><br>If you are embedding within multiple nested iframes you need to specify the origins of all the browser contexts used, for example:<br><br>targetOrigins: [<br>"https://example.com",<br>"https://basket.example.com",<br>"https://ecom.example.com"<br>]<br><br><br><br>You can supply up to nine origins within the targetOrigins field for nested iframes.<br>If the list of origins exceeds five ensure that you:<br><br>- Compare the list of origins in the v2/sessions targetOrigins field against the location.ancestorOrigins of the browser.<br>- Ensure that the count of origins and their content matches in both.  If any origins are absent or mismatched, the system will prevent Microform from loading and display a client-side error message. |
| `AllowedCardNetworks` | `List<string>` | Optional | The list of card networks you want to use for this Microform transaction.<br><br>Microform currently supports the following card networks:<br><br>- VISA<br>- MASTERCARD<br>- AMEX<br>- CARNET<br>- CARTESBANCAIRES<br>- CUP<br>- DINERSCLUB<br>- DISCOVER<br>- EFTPOS<br>- ELO<br>- JAYWAN<br>- JCB<br>- JCREW<br>- KCP<br>- MADA<br>- MAESTRO<br>- MEEZA<br>- PAYPAK<br>- UATP<br><br>**Important:**<br><br>- When integrating Microform (Card) at least one card network should be specified in the allowedCardNetworks field in the capture context request.<br>- When integrating Microform (ACH/eCheck) the allowedCardNetworks field is not required in the capture context request.<br>- When integrating both Microform (Card) and Microform (ACH/eCheck) at least one card network should be specified in the allowedCardNetworks field in the capture context request. |
| `AllowedPaymentTypes` | `List<string>` | Optional | The payment types that are allowed for the merchant.<br><br>Possible values when launching Microform:<br><br>- CARD<br>- CHECK <br><br> |
| `TransientTokenResponseOptions` | [`TransientTokenResponseOptions`](../../doc/models/transient-token-response-options.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

GenerateCaptureContextRequest generateCaptureContextRequest = new GenerateCaptureContextRequest
{
    ClientVersion = "clientVersion4",
    TargetOrigins = new List<string>
    {
        "targetOrigins7",
        "targetOrigins6",
        "targetOrigins5",
    },
    AllowedCardNetworks = new List<string>
    {
        "allowedCardNetworks6",
    },
    AllowedPaymentTypes = new List<string>
    {
        "allowedPaymentTypes8",
        "allowedPaymentTypes9",
        "allowedPaymentTypes0",
    },
    TransientTokenResponseOptions = new TransientTokenResponseOptions
    {
        IncludeCardPrefix = false,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

