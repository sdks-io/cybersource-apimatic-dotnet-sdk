
# Device Information 1

*This model accepts additional fields of type object.*

## Structure

`DeviceInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DeviceType` | `string` | Optional | Account Entry Device Type for Tap to More transactions. This field flows in ISO Field 34 DSID 02 Tag 89.<br><br>Valid Values:<br><br>- `1`: Off-the-shelf mobile consumer<br><br>Mastercard is introducing changes to support commercialization of Tap to More transactions.<br>Acquirers globally must be prepared to send a value of 1 (Off-the-shelf mobile-consumer)<br>in Field 34—Acceptance Environment Data (TLV Format), Dataset ID 02—Acceptance Environment<br>Additional Data, Tag 89—Account Entry Device Type for Tap to More transactions. Visa will<br>map this value to a value of 8 (Remote terminal) in Mastercard Data Element 61.10.<br><br>#### Mapping<br><br>- SCMP API Field: customer_device_type<br>- Simple Order API Field: billTo_deviceType<br>- CCS: device.type<br>- NRTF Key: customer_device_type<br><br>Optional field.<br><br>**Constraints**: *Maximum Length*: `1` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

DeviceInformation1 deviceInformation1 = new DeviceInformation1
{
    DeviceType = "deviceType0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

