
# Tms Payment Instrument Processing Info

*This model accepts additional fields of type object.*

## Structure

`TmsPaymentInstrumentProcessingInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BillPaymentProgramEnabled` | `bool?` | Optional | Flag that indicates that this is a payment for a bill or for an existing contractual loan.<br>Possible Values:<br><br>- `true`: Bill payment or loan payment.<br>- `false` (default): Not a bill payment or loan payment.<br><br># For processor-specific details, see the `bill_payment` field description in [Credit Card Services Using the SCMP API.](https://apps.cybersource.com/library/documentation/dev_guides/CC_Svcs_SCMP_API/html/) |
| `BankTransferOptions` | [`BankTransferOptions4`](../../doc/models/bank-transfer-options-4.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TmsPaymentInstrumentProcessingInfo tmsPaymentInstrumentProcessingInfo = new TmsPaymentInstrumentProcessingInfo
{
    BillPaymentProgramEnabled = false,
    BankTransferOptions = new BankTransferOptions4
    {
        SecCode = "SECCode6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

