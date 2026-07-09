
# Payout Options

Payout fields request parameters

*This model accepts additional fields of type object.*

## Structure

`PayoutOptions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PayoutInquiry` | `bool?` | Optional | If `true` then provide attributes related to fund transfer/payouts. If payout information not found then response will have standard account lookup.<br><br>Possible values:<br><br>- true<br>- false |
| `NetworkId` | `string` | Optional | The networks specified in this field must be a subset of the information provided during program enrollment<br><br>Possible values:<br><br>- 0020 : Accel/Exchange<br>- 0024 : CU24<br>- 0003 : Interlink<br>- 0016 : Maestro<br>- 0018 : NYCE<br>- 0027 : NYCE<br>- 0009 : Pulse<br>- 0017 : Pulse<br>- 0019 : Pulse<br>- 0008 : Star<br>- 0010 : Star<br>- 0011 : Star<br>- 0012 : Star<br>- 0015 : Star<br>- 0002 : Visa/PLUS |
| `AcquirerBin` | `string` | Optional | BIN under which the Funds Transfer application is registered. This must match the information provided during enrollment. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PayoutOptions payoutOptions = new PayoutOptions
{
    PayoutInquiry = false,
    NetworkId = "networkId2",
    AcquirerBin = "acquirerBin8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

