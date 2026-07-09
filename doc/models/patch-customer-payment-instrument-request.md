
# Patch Customer Payment Instrument Request

*This model accepts additional fields of type object.*

## Structure

`PatchCustomerPaymentInstrumentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Links` | [`Links20`](../../doc/models/links-20.md) | Optional, Read-only | - |
| `Id` | `string` | Optional | The Id of the Payment Instrument Token.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `MObject` | `string` | Optional, Read-only | The type.<br><br>Possible Values:<br><br>- paymentInstrument |
| `Default` | `bool?` | Optional | Flag that indicates whether customer payment instrument is the dafault.<br>Possible Values:<br><br>- `true`: Payment instrument is customer's default.<br>- `false`: Payment instrument is not customer's default. |
| `State` | `string` | Optional, Read-only | Issuers state for the card number.<br>Possible Values:<br><br>- ACTIVE<br>- CLOSED : The account has been closed. |
| `Type` | `string` | Optional, Read-only | The type of Payment Instrument.<br>Possible Values:<br><br>- cardHash |
| `BankAccount` | [`BankAccount`](../../doc/models/bank-account.md) | Optional | - |
| `Card` | [`Card13`](../../doc/models/card-13.md) | Optional | - |
| `BuyerInformation` | [`BuyerInformation13`](../../doc/models/buyer-information-13.md) | Optional | - |
| `BillTo` | [`BillTo15`](../../doc/models/bill-to-15.md) | Optional | - |
| `ProcessingInformation` | [`TmsPaymentInstrumentProcessingInfo`](../../doc/models/tms-payment-instrument-processing-info.md) | Optional | - |
| `MerchantInformation` | [`TmsMerchantInformation`](../../doc/models/tms-merchant-information.md) | Optional | - |
| `InstrumentIdentifier` | [`InstrumentIdentifier10`](../../doc/models/instrument-identifier-10.md) | Optional | - |
| `Metadata` | [`Metadata1`](../../doc/models/metadata-1.md) | Optional, Read-only | - |
| `Embedded` | [`Embedded1`](../../doc/models/embedded-1.md) | Optional, Read-only | Additional resources for the Payment Instrument. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PatchCustomerPaymentInstrumentRequest patchCustomerPaymentInstrumentRequest = new PatchCustomerPaymentInstrumentRequest
{
    Links = new Links20
    {
        Self = new Self19
        {
            Href = "href0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Customer = new Customer15
        {
            Href = "href2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Id = "id2",
    MObject = "paymentInstrument",
    MDefault = false,
    State = "ACTIVE",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

