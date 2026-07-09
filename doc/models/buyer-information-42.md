
# Buyer Information 42

*This model accepts additional fields of type object.*

## Structure

`BuyerInformation42`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `VatRegistrationNumber` | `string` | Optional | Customer's VAT registration number for the individual sender tax identification.<br>This field flows in ISO field 104, DSID 63 tag 06.<br><br>Visa is recommending the use of the following business application identifier (BAI) values<br>and merchant category code (MCC) combinations to process domestic bill payments, toll payments,<br>and business-to-business funding transactions as AFTs in Brazil:<br><br>- BB (Business-to-business)<br>- BP (Non-card bill payment)<br>- FT (Funds transfer)<br>- WT (Wallet transfer)<br><br>MCC: 4784<br><br>#### Mapping<br><br>- SCMP API Field: purchaser_vat_registration_number<br>- Simple Order API Field: invoiceHeader_purchaserVATRegistrationNumber<br>- CCS: customer.vatRegistrationNumber<br><br>Optional field.<br><br>**Constraints**: *Maximum Length*: `13` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

BuyerInformation42 buyerInformation42 = new BuyerInformation42
{
    VatRegistrationNumber = "vatRegistrationNumber4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

