
# Fingerprint

*This model accepts additional fields of type object.*

## Structure

`Fingerprint`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TrueIpaddress` | `string` | Optional | Customer’s true IP address detected by the application.<br><br>For details, see the `true_ipaddress` field description in _Device Fingerprinting Guide_ on the [CyberSource Business Center.](https://ebc2.cybersource.com/ebc2/) Click **Decision Manager** > **Documentation** > **Guides** > _Device Fingerprinting Guide_ (PDF link).<br><br>**Constraints**: *Maximum Length*: `255` |
| `Hash` | `string` | Optional | The unique identifier of the device that is returned in the `riskInformation.providers.fingerprint.device_fingerprint_hash` API reply field.<br>For more details about this field, see the `device_fingerprint_hash` field description in the _Device Fingerprinting Guide_ on the [CyberSource Business Center.](https://ebc2.cybersource.com/ebc2/) Click **Decision Manager** > **Documentation** > **Guides** > _Device Fingerprinting Guide_ (PDF link).<br><br>**Constraints**: *Maximum Length*: `255` |
| `SmartId` | `string` | Optional | The device identifier generated from attributes collected during profiling. Returned by a 3rd party when you use device fingerprinting.<br><br>For details, see the `device_fingerprint_smart_id` field description in [CyberSource Decision Manager Device Fingerprinting Guide.](https://www.cybersource.com/developers/documentation/fraud_management)<br><br>**Constraints**: *Maximum Length*: `255` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Fingerprint fingerprint = new Fingerprint
{
    TrueIpaddress = "true_ipaddress6",
    Hash = "hash2",
    SmartId = "smartId6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

