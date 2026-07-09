
# Amount Details 61

Contains all of the amount-related fields.

*This model accepts additional fields of type object.*

## Structure

`AmountDetails61`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TotalAmount` | `string` | Optional | Grand total for the order. This value cannot be negative. You can include a decimal point (.), but no other special characters.<br>CyberSource truncates the amount to the correct number of decimal places.<br><br>**Note** For CTV, FDCCompass, Paymentech processors, the maximum length for this field is 12.<br><br>**Important** Some processors have specific requirements and limitations, such as maximum amounts and maximum field lengths.<br><br>If your processor supports zero amount authorizations, you can set this field to 0 for the authorization to check if the card is lost or stolen.<br><br>#### Card Present<br><br>Required to include either this field or `orderInformation.lineItems[].unitPrice` for the order.<br><br>#### Invoicing / Pay By Link<br><br>Required for creating a new invoice or payment link.<br><br>#### PIN Debit<br><br>Amount you requested for the PIN debit purchase. This value is returned for partial authorizations. The issuing bank can approve a partial amount if the balance on the debit card is less than the requested transaction amount.<br><br>Required field for PIN Debit purchase and PIN Debit credit requests.<br>Optional field for PIN Debit reversal requests.<br><br>#### GPX<br><br>This field is optional for reversing an authorization or credit; however, for all other processors, these fields are required.<br><br>#### DCC with a Third-Party Provider<br><br>Set this field to the converted amount that was returned by the DCC provider. You must include either this field or the 1st line item in the order and the specific line-order amount in your request.<br><br>#### DCC for First Data<br><br>Not used.<br><br>**Constraints**: *Maximum Length*: `19` |
| `Currency` | `string` | Optional | Currency used for the order. Use the three-character [ISO Standard Currency Codes.](http://apps.cybersource.com/library/documentation/sbc/quickref/currencies.pdf)<br><br>#### Used by<br><br>**Authorization**<br>Required field.<br><br>**Authorization Reversal**<br>For an authorization reversal (`reversalInformation`) or a capture (`processingOptions.capture` is set to `true`), you must use the same currency that you used in your payment authorization request.<br><br>#### PIN Debit<br><br>Currency for the amount you requested for the PIN debit purchase. This value is returned for partial authorizations. The issuing bank can approve a partial amount if the balance on the debit card is less than the requested transaction amount. For the possible values, see the [ISO Standard Currency Codes](https://developer.cybersource.com/library/documentation/sbc/quickref/currencies.pdf).<br>Returned by PIN debit purchase.<br><br>For PIN debit reversal requests, you must use the same currency that was used for the PIN debit purchase or PIN debit credit that you are reversing.<br>For the possible values, see the [ISO Standard Currency Codes](https://developer.cybersource.com/library/documentation/sbc/quickref/currencies.pdf).<br><br>Required field for PIN Debit purchase and PIN Debit credit requests.<br>Optional field for PIN Debit reversal requests.<br><br>#### GPX<br><br>This field is optional for reversing an authorization or credit.<br><br>#### DCC for First Data<br><br>Your local currency.<br><br>#### Tax Calculation<br><br>Required for international tax and value added tax only.<br>Optional for U.S. and Canadian taxes.<br>Your local currency.<br><br>**Constraints**: *Maximum Length*: `3` |
| `BalanceAmount` | `string` | Optional | Remaining balance on the account.<br><br>Returned by authorization service.<br><br>#### PIN debit<br><br>Remaining balance on the prepaid card.<br><br>Returned by PIN debit purchase.<br><br>**Constraints**: *Maximum Length*: `12` |
| `DiscountAmount` | `string` | Optional | Total discount amount applied to the order.<br><br>**Constraints**: *Maximum Length*: `15` |
| `DiscountPercent` | `string` | Optional | The total discount percentage applied to the order.<br><br>**Constraints**: *Maximum Length*: `7` |
| `SubAmount` | `string` | Optional | Sub-amount of the order.<br><br>**Constraints**: *Maximum Length*: `25` |
| `MinimumPartialAmount` | `string` | Optional | The minimum partial amount required to pay the invoice. |
| `TaxDetails` | [`TaxDetails13`](../../doc/models/tax-details-13.md) | Optional | Contains all of the tax-related fields for the order. |
| `Freight` | [`Freight`](../../doc/models/freight.md) | Optional | Contains all of the shipping-related fields for the order. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AmountDetails61 amountDetails61 = new AmountDetails61
{
    TotalAmount = "totalAmount2",
    Currency = "currency8",
    BalanceAmount = "balanceAmount0",
    DiscountAmount = "discountAmount0",
    DiscountPercent = "discountPercent4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

