
# Payment Information 3

*This model accepts additional fields of type object.*

## Structure

`PaymentInformation3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentType` | [`PaymentType1`](../../doc/models/payment-type-1.md) | Optional | - |
| `MerchantLimitedAcceptanceIndicator` | `string` | Optional | Mastercard One Credential merchant limited acceptance indicator. Mastercard One Credential connects multiple Mastercard payment methods and allows cardhollers to access various options and set payment preferences.<br><br>This field indicates which Mastercard One Credential funding PAN acceptance brands should NOT be assigned for this transaction.<br><br>This field flows in ISO field 34, DSID 02 tag DB, mapped to Mastercard Data Element (DE) 48, Sub element 02, Subfield 01.<br><br>Possible values:<br><br>- `C`: Do not assign a Mastercard One Credential funding PAN containing the Mastercard Credit Acceptance Brand for this transaction<br>- `D`: Do not assign a Mastercard One Credential funding PAN containing the Debit Mastercard Acceptance Brand for this transaction<br>- `M`: Do not assign a Mastercard One Credential funding PAN containing the Maestro Acceptance Brand for this transaction<br><br>This field is supported for Authorization reversal request.<br><br>#### Used by<br><br>**Authorization Reversal Request**<br>Optional field.<br><br>**Constraints**: *Maximum Length*: `1` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentInformation3 paymentInformation3 = new PaymentInformation3
{
    PaymentType = new PaymentType1
    {
        Method = new Method1
        {
            Name = "name6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    MerchantLimitedAcceptanceIndicator = "merchantLimitedAcceptanceIndicator4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

