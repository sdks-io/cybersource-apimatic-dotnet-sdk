
# Japan Payment Options 3

*This model accepts additional fields of type object.*

## Structure

`JapanPaymentOptions3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentMethod` | `string` | Optional | This value is a 2-digit code indicating the payment method.<br>Use Payment Method Code value that applies to the tranasction.<br><br>- 10 (One-time payment)<br>- 21, 22, 23, 24  (Bonus(one-time)payment)<br>- 61 (Installment payment)<br>- 31, 32, 33, 34  (Integrated (Bonus + Installment)payment)<br>- 80 (Revolving payment)<br><br>**Constraints**: *Maximum Length*: `2` |
| `TerminalId` | `string` | Optional | Unique Japan Credit Card Association (JCCA) terminal identifier.<br><br>The difference between this field and the `pointOfSaleInformation.terminalID` field is that you can define<br>`pointOfSaleInformation.terminalID`, but `processingInformation.japanPaymentOptions.terminalId` is<br>defined by the JCCA and is used only in Japan.<br><br>This field is supported only on CyberSource through VisaNet and JCN Gateway.<br><br>Optional field.<br><br>**Constraints**: *Maximum Length*: `13` |
| `BusinessName` | `string` | Optional | Business name in Japanese characters. This field is supported only on JCN Gateway and for the Sumitomo Mitsui Card Co. acquirer on CyberSource through VisaNet.<br><br>**Constraints**: *Maximum Length*: `25` |
| `BusinessNameKatakana` | `string` | Optional | Business name in Katakana characters. This field is supported only on JCN Gateway and for the Sumitomo Mitsui Card Co. acquirer on CyberSource through VisaNet.<br><br>**Constraints**: *Maximum Length*: `25` |
| `BusinessNameEnglish` | `string` | Optional | Business name in English characters. This field is supported only on JCN Gateway and for the Sumitomo Mitsui Card Co. acquirer on CyberSource through VisaNet.<br><br>**Constraints**: *Maximum Length*: `25` |
| `Bonuses` | [`List<Bonuse>`](../../doc/models/bonuse.md) | Optional | An array of objects, each of which contains a bonus month and bonus amount.<br>Length of bonuses array is equal to the number of bonuses.  Max length = 6.<br>In case of bonus month and amount not specified, null objects to be returned in the array.<br>Example: bonuses : [ {"month": "1","amount": "200"}, {"month": "3","amount": "2500"}, null] |
| `FirstBillingMonth` | `string` | Optional | Billing month in MM format.<br><br>**Constraints**: *Maximum Length*: `2` |
| `NumberOfInstallments` | `string` | Optional | Number of Installments. |
| `PreApprovalType` | `string` | Optional | This will contain the details of the kind of transaction that has been processe. Used only for Japan.<br>Possible Values:<br><br>- 0 = Normal (authorization with amount and clearing/settlement; data capture or paper draft)<br>- 1 = Negative card authorization (authorization-only with 0 or 1 amount)<br>- 2 = Reservation of authorization (authorization-only with amount)<br>- 3 = Cancel transaction<br>- 4 = Merchant-initiated reversal/refund transactions<br>- 5 = Cancel reservation of authorization<br>- 6 = Post authorization<br><br>**Constraints**: *Maximum Length*: `1` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

JapanPaymentOptions3 japanPaymentOptions3 = new JapanPaymentOptions3
{
    PaymentMethod = "paymentMethod6",
    TerminalId = "terminalId6",
    BusinessName = "businessName6",
    BusinessNameKatakana = "businessNameKatakana0",
    BusinessNameEnglish = "businessNameEnglish4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

