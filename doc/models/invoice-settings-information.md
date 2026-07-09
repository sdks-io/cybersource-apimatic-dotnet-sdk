
# Invoice Settings Information

*This model accepts additional fields of type object.*

## Structure

`InvoiceSettingsInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MerchantLogo` | `string` | Optional | The image file, which must be encoded in Base64 format. Supported file formats are `png`, `jpg`, and `gif`. The image file size restriction is 1 MB.<br><br>**Constraints**: *Maximum Length*: `10000000` |
| `MerchantDisplayName` | `string` | Optional | The merchant's display name shown on the invoice.<br><br>**Constraints**: *Maximum Length*: `100` |
| `CustomEmailMessage` | `string` | Optional | The content of the email message that we send to your customers.<br><br>**Constraints**: *Maximum Length*: `2000` |
| `EnableReminders` | `bool?` | Optional | Whether you would like us to send an auto-generated reminder email to your invoice recipients. Currently, this reminder email is sent five days before the invoice is due and one day after it is past due. |
| `HeaderStyle` | [`HeaderStyle`](../../doc/models/header-style.md) | Optional | - |
| `DeliveryLanguage` | `string` | Optional | The language of the email that we send to your customers. Possible values are `zh-CN`, `zh-TW`, `en-US`, `fr-FR`, `de-DE`, `ja-JP`, `pt-BR`, `ru-RU` and `es-419`.<br><br>**Constraints**: *Maximum Length*: `6` |
| `DefaultCurrencyCode` | `string` | Optional | Currency used for the order. Use the three-character [ISO Standard Currency Codes.](http://apps.cybersource.com/library/documentation/sbc/quickref/currencies.pdf)<br><br>#### Used by<br><br>**Authorization**<br>Required field.<br><br>**Authorization Reversal**<br>For an authorization reversal (`reversalInformation`) or a capture (`processingOptions.capture` is set to `true`), you must use the same currency that you used in your payment authorization request.<br><br>#### PIN Debit<br><br>Currency for the amount you requested for the PIN debit purchase. This value is returned for partial authorizations. The issuing bank can approve a partial amount if the balance on the debit card is less than the requested transaction amount. For the possible values, see the [ISO Standard Currency Codes](https://developer.cybersource.com/library/documentation/sbc/quickref/currencies.pdf).<br>Returned by PIN debit purchase.<br><br>For PIN debit reversal requests, you must use the same currency that was used for the PIN debit purchase or PIN debit credit that you are reversing.<br>For the possible values, see the [ISO Standard Currency Codes](https://developer.cybersource.com/library/documentation/sbc/quickref/currencies.pdf).<br><br>Required field for PIN Debit purchase and PIN Debit credit requests.<br>Optional field for PIN Debit reversal requests.<br><br>#### GPX<br><br>This field is optional for reversing an authorization or credit.<br><br>#### DCC for First Data<br><br>Your local currency.<br><br>#### Tax Calculation<br><br>Required for international tax and value added tax only.<br>Optional for U.S. and Canadian taxes.<br>Your local currency.<br><br>**Constraints**: *Maximum Length*: `3` |
| `PayerAuthenticationInInvoicing` | `string` | Optional | For a merchant's invoice payments, enable 3D Secure payer authentication version 1, update to 3D Secure version 2, or disable 3D Secure. Possible values are:<br><br>- `enable`<br>- `update`<br>- `disable`<br><br>**Constraints**: *Maximum Length*: `7` |
| `ShowVatNumber` | `bool?` | Optional | Display VAT number on Invoice.<br><br>**Default**: `false` |
| `VatRegistrationNumber` | `string` | Optional | Your government-assigned tax identification number.<br><br>#### Tax Calculation<br><br>Required field for value added tax only. Not applicable to U.S. and Canadian taxes.<br><br>**Constraints**: *Maximum Length*: `21` |
| `ShipTo` | `bool?` | Optional | Collect the payers shipping address.<br><br>**Default**: `false` |
| `PhoneNumber` | `bool?` | Optional | Collect the payers phone number.<br><br>**Default**: `false` |
| `Email` | `bool?` | Optional | Collect the payers email address when the email address is not known or confirm it if it is known at the time of invoice creation.<br><br>**Default**: `false` |
| `EnableMerchantEmailNotifications` | `bool?` | Optional | Whether you would like to receive payment notification for successful transaction<br><br>**Default**: `false` |
| `CustomLabels` | [`List<CustomLabel>`](../../doc/models/custom-label.md) | Optional | A list of custom labels that allows you to override (rename) default field names and control the visibility of specific fields on invoices and items. If the list is empty, the labels will not be overwritten. |
| `CustomRedirectUrls` | [`CustomRedirectUrls`](../../doc/models/custom-redirect-urls.md) | Optional | Object containing custom redirect URLs for different payment outcomes. Each property allows specifying a URL to which the customer will be redirected after a payment event. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

InvoiceSettingsInformation invoiceSettingsInformation = new InvoiceSettingsInformation
{
    MerchantLogo = "merchantLogo8",
    MerchantDisplayName = "merchantDisplayName6",
    CustomEmailMessage = "customEmailMessage2",
    EnableReminders = false,
    HeaderStyle = new HeaderStyle
    {
        FontColor = "fontColor6",
        BackgroundColor = "backgroundColor4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ShowVatNumber = false,
    ShipTo = false,
    PhoneNumber = false,
    Email = false,
    EnableMerchantEmailNotifications = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

