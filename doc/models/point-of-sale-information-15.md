
# Point of Sale Information 15

*This model accepts additional fields of type object.*

## Structure

`PointOfSaleInformation15`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TerminalId` | `string` | Optional | Identifier for the terminal at your retail location. You can define this value yourself, but consult the processor for requirements.<br><br>#### CyberSource through VisaNet<br><br>A list of all possible values is stored in your CyberSource account. If terminal ID validation is enabled for<br>your CyberSource account, the value you send for this field is validated against the list each time you include<br>the field in a request. To enable or disable terminal ID validation, contact CyberSource Customer Support.<br><br>When you do not include this field in a request, CyberSource uses the default value that is defined in your CyberSource account.<br><br>#### FDC Nashville Global<br><br>To have your account configured to support this field, contact CyberSource Customer Support. This value must be a value that FDC Nashville Global issued to you.<br><br>#### For Payouts<br><br>This field is applicable for CyberSource through VisaNet.<br><br>#### GPX<br><br>Identifier for the terminal at your retail location. A list of all possible values is stored in your account.<br>If terminal ID validation is enabled for your account, the value you send for this field is validated against<br>the list each time you include the field in a request. To enable or disable terminal ID validation, contact<br>customer support.<br><br>When you do not include this field in a request, the default value that is defined in your account is used.<br><br>Optional for authorizations.<br><br>#### Used by<br><br>**Authorization**<br>Optional for the following processors. When you do not include this field in a request, the default value that is<br>defined in your account is used.<br><br>- American Express Direct<br>- Credit Mutuel-CIC<br>- FDC Nashville Global<br>- SIX<br>- Chase Paymentech Solutions: Optional field. If you include this field in your request, you must also include `pointOfSaleInformation.catLevel`.<br>- FDMS Nashville: The default value that is defined in your account is used.<br>- GPX<br>- OmniPay Direct: Optional field.<br><br>For the following processors, this field is not used.<br><br>- GPN<br>- JCN Gateway<br>- RBS WorldPay Atlanta<br>- TSYS Acquiring Solutions<br>- Worldpay VAP<br><br>#### Card Present reply<br><br>Terminal identifier assigned by the acquirer. This value must be printed on the receipt.<br><br>**Constraints**: *Maximum Length*: `8` |
| `TerminalSerialNumber` | `string` | Optional | Terminal serial number assigned by the hardware manufacturer. This value is provided by the client software that<br>is installed on the POS terminal.<br><br>This value is not forwarded to the processor. Instead, the value is forwarded to the reporting functionality.<br><br>#### Used by<br><br>**Authorization and Credit**<br>Optional. This field is supported only by client software that is installed on your POS terminals for the<br>following processors:<br><br>- American Express Direct<br>- Credit Mutuel-CIC<br>- FDC Nashville Global<br>- OmniPay Direct<br>- SIX<br><br>**Constraints**: *Maximum Length*: `32` |
| `DeviceId` | `string` | Optional | Value created by the client software that uniquely identifies the POS device.<br>CyberSource does not forward this value to the processor. Instead, the value is forwarded to<br>the CyberSource reporting functionality.<br><br>This field is supported only for authorizations and credits on these processors:<br><br>- American Express Direct<br>- Credit Mutuel-CIC<br>- FDC Nashville Global<br>- OmniPay Direct<br>- SIX<br><br>Optional field.<br>String (32) |
| `Partner` | [`Partner35`](../../doc/models/partner-35.md) | Optional | - |
| `Emv` | [`Emv2`](../../doc/models/emv-2.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PointOfSaleInformation15 pointOfSaleInformation15 = new PointOfSaleInformation15
{
    TerminalId = "terminalId2",
    TerminalSerialNumber = "terminalSerialNumber8",
    DeviceId = "deviceId0",
    Partner = new Partner35
    {
        OriginalTransactionId = "originalTransactionId0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Emv = new Emv2
    {
        Tags = "tags4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

