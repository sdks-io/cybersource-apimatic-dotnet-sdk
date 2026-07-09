
# Amount Details 2

*This model accepts additional fields of type object.*

## Structure

`AmountDetails2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TotalAmount` | `string` | Optional | Amount you requested for the payment or capture.<br><br>This value is returned for partial authorizations.<br>This field is also returned on incremental authorizations will contain the aggregated amount from the original authorizations and all the incremental authorizations.<br><br>**Constraints**: *Maximum Length*: `15` |
| `AuthorizedAmount` | `string` | Optional | Amount that was authorized.<br><br>Returned by authorization service.<br><br>#### PIN debit<br><br>Amount of the purchase.<br><br>Returned by PIN debit purchase.<br><br>**Constraints**: *Maximum Length*: `15` |
| `CashbackAmount` | `string` | Optional | This field contains the purchase cashback amount expressed in the acquirer transaction currency.<br>Use this field only for clearing with your acquirer.<br><br>**Constraints**: *Maximum Length*: `12` |
| `Currency` | `string` | Optional | Currency used for the order. Use the three-character [ISO Standard Currency Codes.](http://apps.cybersource.com/library/documentation/sbc/quickref/currencies.pdf)<br><br>#### Used by<br><br>**Authorization**<br>Required field.<br><br>**Authorization Reversal**<br>For an authorization reversal (`reversalInformation`) or a capture (`processingOptions.capture` is set to `true`), you must use the same currency that you used in your payment authorization request.<br><br>#### PIN Debit<br><br>Currency for the amount you requested for the PIN debit purchase. This value is returned for partial authorizations. The issuing bank can approve a partial amount if the balance on the debit card is less than the requested transaction amount. For the possible values, see the [ISO Standard Currency Codes](https://developer.cybersource.com/library/documentation/sbc/quickref/currencies.pdf).<br>Returned by PIN debit purchase.<br><br>For PIN debit reversal requests, you must use the same currency that was used for the PIN debit purchase or PIN debit credit that you are reversing.<br>For the possible values, see the [ISO Standard Currency Codes](https://developer.cybersource.com/library/documentation/sbc/quickref/currencies.pdf).<br><br>Required field for PIN Debit purchase and PIN Debit credit requests.<br>Optional field for PIN Debit reversal requests.<br><br>#### GPX<br><br>This field is optional for reversing an authorization or credit.<br><br>#### DCC for First Data<br><br>Your local currency.<br><br>#### Tax Calculation<br><br>Required for international tax and value added tax only.<br>Optional for U.S. and Canadian taxes.<br>Your local currency.<br><br>**Constraints**: *Maximum Length*: `3` |
| `SettlementAmount` | `string` | Optional | This is a multicurrency field. It contains the transaction amount (field 4), converted to the Currency used to bill the cardholder’s account.<br>This field is returned for OCT transactions.<br><br>**Constraints**: *Maximum Length*: `12` |
| `SettlementCurrency` | `string` | Optional | This is a multicurrency-only field. It contains a 3-digit numeric code that identifies the currency used by the issuer to bill the cardholder's account.<br>This field is returned for OCT transactions.<br><br>**Constraints**: *Maximum Length*: `3` |
| `OriginalAmount` | `string` | Optional | Amount in your original local pricing currency.<br><br>This value cannot be negative. You can include a decimal point (.) in this field to denote the currency<br>exponent, but you cannot include any other special characters.<br><br>If needed, CyberSource truncates the amount to the correct number of decimal places.<br><br>**Constraints**: *Maximum Length*: `15` |
| `OriginalCurrency` | `string` | Optional | Your local pricing currency code.<br><br>For the possible values, see the [ISO Standard Currency Codes.](http://apps.cybersource.com/library/documentation/sbc/quickref/currencies.pdf)<br><br>**Constraints**: *Maximum Length*: `15` |
| `ProcessorTransactionFee` | `string` | Optional | Amount up to N digit after the decimals separator as defined in ISO 4217 for the appropriate currency code.<br><br>**Constraints**: *Maximum Length*: `15` |
| `ExchangeRate` | `string` | Optional | The rate of conversion of the currency given in the request to CNY. The conversion happens at the time when Alipay’s trade order is created<br><br>**Constraints**: *Maximum Length*: `17` |
| `ForeignCurrency` | `string` | Optional | Currency code for the transaction performed in cross border currency.<br><br>**Constraints**: *Maximum Length*: `3` |
| `ForeignAmount` | `string` | Optional | The transaction amount in CNY.<br><br>**Constraints**: *Maximum Length*: `11` |
| `DiscountAmount` | `string` | Optional | If coupons/vouchers are used in the transaction, the discount amount redeemed in the settlement currency will be returned. Otherwise, no return.<br><br>**Constraints**: *Maximum Length*: `11` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AmountDetails2 amountDetails2 = new AmountDetails2
{
    TotalAmount = "totalAmount4",
    AuthorizedAmount = "authorizedAmount0",
    CashbackAmount = "cashbackAmount6",
    Currency = "currency0",
    SettlementAmount = "settlementAmount0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

