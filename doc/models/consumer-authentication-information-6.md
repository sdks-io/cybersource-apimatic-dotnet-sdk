
# Consumer Authentication Information 6

*This model accepts additional fields of type object.*

## Structure

`ConsumerAuthenticationInformation6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccessToken` | `string` | Optional | JSON Web Token (JWT) used to authenticate the consumer with the authentication provider, such as, CardinalCommerce or Rupay.<br>Note - Max Length of this field is 2048 characters. |
| `ReferenceId` | `string` | Optional | This identifier represents cardinal has started device data collection session and this must be passed in<br>Authentication JWT to Cardinal when invoking the deviceDataCollectionUrl.<br><br>**Constraints**: *Maximum Length*: `50` |
| `DeviceDataCollectionUrl` | `string` | Optional | The deviceDataCollectionUrl is the location to send the Authentication JWT when invoking the Device Data collection process.<br><br>**Constraints**: *Maximum Length*: `100` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ConsumerAuthenticationInformation6 consumerAuthenticationInformation6 = new ConsumerAuthenticationInformation6
{
    AccessToken = "accessToken6",
    ReferenceId = "referenceId0",
    DeviceDataCollectionUrl = "deviceDataCollectionUrl2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

