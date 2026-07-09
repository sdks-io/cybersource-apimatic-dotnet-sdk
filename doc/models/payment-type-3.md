
# Payment Type 3

*This model accepts additional fields of type object.*

## Structure

`PaymentType3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | A Payment Type is an agreed means for a payee to receive legal tender from a payer. The way one pays for a commercial financial transaction. Examples: Card, Bank Transfer, Digital, Direct Debit.<br>Possible values:<br><br>- `CARD` (use this for a PIN debit transaction)<br>- `CHECK` (use this for all eCheck payment transactions - ECP Debit, ECP Follow-on Credit, ECP StandAlone Credit)<br>- `bankTransfer` (use for Online Bank Transafer for methods such as P24, iDeal, Estonia Bank, KCP)<br>- `localCard` (KCP Local card via Altpay)<br>- `carrierBilling` (KCP Carrier Billing via Altpay) |
| `SubTypeName` | `string` | Optional | In case the APM supports multiple modes of initiation (e.g. Alipay via QR Code or Barcode) |
| `Method` | [`Method2`](../../doc/models/method-2.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentType3 paymentType3 = new PaymentType3
{
    Name = "name2",
    SubTypeName = "subTypeName6",
    Method = new Method2
    {
        Name = "name6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

