
# Post Tokenized Card Request

*This model accepts additional fields of type object.*

## Structure

`PostTokenizedCardRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountReferenceId` | `string` | Optional | An identifier provided by the issuer for the account.<br>**Required when source is ISSUER.** |
| `ConsumerId` | `string` | Optional | Identifier of the consumer within the wallet. Maximum 24 characters for VTS.<br><br>**Constraints**: *Maximum Length*: `36` |
| `CreatePanInstrumentIdentifier` | `bool?` | Optional | Specifies whether the Instrument Identifier should be created (true) or not (false) with the PAN provided for the Network Token Provision request.<br>Possible Values:<br><br>- `true`: The InstrumentIdentifier should be created.<br>- `false`: The InstrumentIdentifier should not be created. |
| `Source` | `string` | Required | Source of the card details.<br>Possible Values:<br><br>- ONFILE<br>- TOKEN<br>- ISSUER |
| `Card` | [`Card24`](../../doc/models/card-24.md) | Optional | - |
| `Passcode` | [`Passcode`](../../doc/models/passcode.md) | Optional | Passcode by issuer for ID&V. |
| `BillTo` | [`BillTo20`](../../doc/models/bill-to-20.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PostTokenizedCardRequest postTokenizedCardRequest = new PostTokenizedCardRequest
{
    Source = "source6",
    AccountReferenceId = "accountReferenceId0",
    ConsumerId = "consumerId2",
    CreatePanInstrumentIdentifier = false,
    Card = new Card24
    {
        Number = "number6",
        ExpirationMonth = "expirationMonth4",
        ExpirationYear = "expirationYear0",
        Type = "type4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Passcode = new Passcode
    {
        MValue = "value6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

