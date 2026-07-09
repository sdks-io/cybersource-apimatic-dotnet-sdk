
# Processing Information 20

*This model accepts additional fields of type object.*

## Structure

`ProcessingInformation20`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CommerceIndicator` | `string` | Optional | Type of transaction. Used to determine fees based on channel.<br><br>Possible values:<br><br>- aesk: American Express SafeKey authentication was successful.<br>- aesk_attempted: American Express SafeKey authentication was attempted but did not succeed. • install: Installment payment.<br>- install_internet: Non-U.S. e-commerce (Internet) installment payment. This value is supported only on Visa Platform Connect.<br>- internet (default for authorizations): E-commerce order placed using a web site.<br>- js: JCB J/Secure authentication was successful.<br>- js_attempted: JCB J/Secure authentication was attempted but did not succeed.<br>- moto: Mail order or telephone order.<br>- moto_cc: Mail order or telephone order from a call center. This value is supported only on the Asia, Middle East, and Africa Gateway.<br>- pb: ProtectBuy authentication was successful.<br>- pb_attempted: ProtectBuy authentication was attempted but did not succeed.<br>- recurring: Recurring payment that is a U.S. transaction or non-U.S. mail order / telephone order (MOTO) transaction.<br>- recurring_internet: Recurring payment that is a non-U.S. e-commerce (Internet) transaction.<br>- retail: Card-present transaction.<br>- spa: For Mastercard Identity Check: Authentication was successful or was attempted but did not succeed. The e-commerce indicator for all Mastercard Identity Check transactions, including authentication attempts, must be set to spa.<br>- spa_attempted: Authentication for a co-badged Mastercard and Cartes Bancaires card was attempted but did not succeed.<br>- spa_failure: – For Mastercard Identity Check: Authentication failed. This value is supported only on Elavon, HSBC, and Streamline.<br>- vbv: – For Visa Secure: Authentication was successful.<br>- vbv_attempted: – For Visa Secure: Authentication was attempted but did not succeed.<br>- vbv_failure: – For Visa Secure: Authentication failed. This value is supported only on HSBC and Streamline.<br><br>**Constraints**: *Maximum Length*: `20` |
| `PaymentCompletionTimeout` | `string` | Optional | Period after which an authorization request to the consumer expires due to inactivity. Value in seconds (e.g., 86400 for one day).<br><br>**Constraints**: *Maximum Length*: `7` |
| `ActionList` | `List<string>` | Optional | - Use `CONSUMER_AUTHENTICATION` to use Payer Authentication along with Decision Manager. For any other value, only Decision Manager will run.<br>- Use `WATCHLIST_SCREENING`  when you want to call Watchlist Screening service.<br>- Use `BILLING_AGREEMENT_CREATE` when Paypal billing agreements service is requested.<br>- Use `UPDATE_AGREEMENT`<br>- Use `CANCEL_AGREEMENT`<br>- Use `AP_UPDATE_AGREEMENT` when Alternative Payment update mandate service is requested.<br>- Use `AP_CANCEL_AGREEMENT` when Alternative Payment revoke mandate service is requested.<br>- Use `AP_REFRESH_AGREEMENT_STATUS` when Alternative Payment mandate status service is requested. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ProcessingInformation20 processingInformation20 = new ProcessingInformation20
{
    CommerceIndicator = "commerceIndicator6",
    PaymentCompletionTimeout = "paymentCompletionTimeout4",
    ActionList = new List<string>
    {
        "actionList5",
        "actionList6",
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

