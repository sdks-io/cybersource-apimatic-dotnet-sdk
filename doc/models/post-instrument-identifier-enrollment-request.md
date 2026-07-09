
# Post Instrument Identifier Enrollment Request

*This model accepts additional fields of type object.*

## Structure

`PostInstrumentIdentifierEnrollmentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Links` | [`Links21`](../../doc/models/links-21.md) | Optional, Read-only | - |
| `Id` | `string` | Optional | The Id of the Instrument Identifier Token. |
| `MObject` | `string` | Optional, Read-only | The type.<br><br>Possible Values:<br><br>- instrumentIdentifier |
| `State` | `string` | Optional, Read-only | Issuers state for the card number.<br>Possible Values:<br><br>- ACTIVE<br>- CLOSED : The account has been closed. |
| `Type` | `string` | Optional | The type of Instrument Identifier.<br>Possible Values:<br><br>- enrollable card<br>- enrollable token |
| `Source` | `string` | Optional | Source of the card details.<br>Possible Values:<br><br>- CONTACTLESS_TAP |
| `TokenProvisioningInformation` | [`TokenProvisioningInformation`](../../doc/models/token-provisioning-information.md) | Optional | - |
| `Card` | [`Card14`](../../doc/models/card-14.md) | Optional | The expirationMonth, expirationYear and securityCode is sent to the issuer as part of network token enrollment and is not stored under the Instrument Identifier. |
| `PointOfSaleInformation` | [`TmsPointOfSaleInformation`](../../doc/models/tms-point-of-sale-information.md) | Optional | - |
| `BankAccount` | [`BankAccount1`](../../doc/models/bank-account-1.md) | Optional | - |
| `TokenizedCard` | [`Tmsv2TokenizedCard`](../../doc/models/tmsv-2-tokenized-card.md) | Optional | - |
| `Issuer` | [`Issuer4`](../../doc/models/issuer-4.md) | Optional, Read-only | - |
| `ProcessingInformation` | [`ProcessingInformation29`](../../doc/models/processing-information-29.md) | Optional | - |
| `BillTo` | [`BillTo16`](../../doc/models/bill-to-16.md) | Optional | This information is sent to the issuer as part of network token enrollment and is not stored under the Instrument Identifier. |
| `Metadata` | [`Metadata3`](../../doc/models/metadata-3.md) | Optional, Read-only | - |
| `Embedded` | [`Embedded2`](../../doc/models/embedded-2.md) | Optional, Read-only | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PostInstrumentIdentifierEnrollmentRequest postInstrumentIdentifierEnrollmentRequest = new PostInstrumentIdentifierEnrollmentRequest
{
    Links = new Links21
    {
        Self = new Self20
        {
            Href = "href0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        PaymentInstruments = new PaymentInstruments1
        {
            Href = "href0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        TokenizedCards = new TokenizedCards
        {
            Href = "href0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Id = "id8",
    MObject = "instrumentIdentifier",
    State = "ACTIVE",
    Type = "type2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

