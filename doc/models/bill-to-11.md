
# Bill to 11

*This model accepts additional fields of type object.*

## Structure

`BillTo11`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Title` | `string` | Optional | Title.<br><br>**Constraints**: *Maximum Length*: `60` |
| `FirstName` | `string` | Optional | Customer’s first name. This name must be the same as the name on the card.<br><br>**Important** It is your responsibility to determine whether a field is required for the transaction you are requesting.<br><br>#### SEPA<br><br>Required for Create Mandate and Import Mandate<br><br>#### BACS<br><br>Required for Import Mandate<br><br>#### CyberSource Latin American Processing<br><br>**Important** For an authorization request, CyberSource Latin American Processing concatenates `orderInformation.billTo.firstName` and `orderInformation.billTo.lastName`. If the concatenated value exceeds 30 characters, CyberSource Latin American Processing declines the authorization request.\<br>**Note** CyberSource Latin American Processing is the name of a specific processing connection that CyberSource supports. In the CyberSource API documentation, CyberSource Latin American Processing does not refer to the general topic of processing in Latin America. The information in this field description is for the specific processing connection called _CyberSource Latin American Processing_. It is not for any other Latin American processors that CyberSource supports.<br><br>#### CyberSource through VisaNet<br><br>Credit card networks cannot process transactions that contain non-ASCII characters. CyberSource through VisaNet accepts and stores non-ASCII characters correctly and displays them correctly in reports. However, the limitations of the credit card networks prevent CyberSource through VisaNet from transmitting non-ASCII characters to the credit card networks. Therefore, CyberSource through VisaNet replaces non-ASCII characters with meaningless ASCII characters for transmission to the credit card networks.<br><br>#### For Payouts:<br><br>This field may be sent only for FDC Compass.<br><br>#### Chase Paymentech Solutions<br><br>Optional field.<br><br>#### Credit Mutuel-CIC<br><br>Optional field.<br><br>#### OmniPay Direct<br><br>Optional field.<br><br>#### SIX<br><br>Optional field.<br><br>#### TSYS Acquiring Solutions<br><br>Required when `processingInformation.billPaymentOptions.billPayment=true` and `pointOfSaleInformation.entryMode=keyed`.<br><br>#### Worldpay VAP<br><br>Optional field.<br><br>#### All other processors<br><br>Not used.<br><br>**Constraints**: *Maximum Length*: `60` |
| `MiddleName` | `string` | Optional | Customer’s middle name.<br><br>**Constraints**: *Maximum Length*: `60` |
| `LastName` | `string` | Optional | Customer’s last name. This name must be the same as the name on the card.<br><br>**Important** It is your responsibility to determine whether a field is required for the transaction you are requesting.<br><br>#### SEPA<br><br>Required for Create Mandate and Import Mandate<br><br>#### BACS<br><br>Required for Import Mandate<br><br>#### Chase Paymentech Solutions<br><br>Optional field.<br><br>#### Credit Mutuel-CIC<br><br>Optional field.<br><br>#### CyberSource Latin American Processing<br><br>**Important** For an authorization request, CyberSource Latin American Processing concatenates `orderInformation.billTo.firstName` and `orderInformation.billTo.lastName`. If the concatenated value exceeds 30 characters, CyberSource Latin American Processing declines the authorization request.\<br>**Note** CyberSource Latin American Processing is the name of a specific processing connection that CyberSource supports. In the CyberSource API documentation, CyberSource Latin American Processing does not refer to the general topic of processing in Latin America. The information in this field description is for the specific processing connection called CyberSource Latin American Processing. It is not for any other Latin American processors that CyberSource supports.<br><br>#### CyberSource through VisaNet<br><br>Credit card networks cannot process transactions that contain non-ASCII characters. CyberSource through VisaNet accepts and stores non-ASCII characters correctly and displays them correctly in reports. However, the limitations of the credit card networks prevent CyberSource through VisaNet from transmitting non-ASCII characters to the credit card networks. Therefore, CyberSource through VisaNet replaces non-ASCII characters with meaningless ASCII characters for transmission to the credit card networks.<br><br>#### For Payouts:<br><br>This field may be sent only for FDC Compass.<br><br>#### OmniPay Direct<br><br>Optional field.<br><br>#### RBS WorldPay Atlanta<br><br>Optional field.<br><br>#### SIX<br><br>Optional field.<br><br>#### TSYS Acquiring Solutions<br><br>Required when `processingInformation.billPaymentOptions.billPayment=true` and `pointOfSaleInformation.entryMode=keyed`.<br><br>#### Worldpay VAP<br><br>Optional field.<br><br>#### All other processors<br><br>Not used.<br><br>**Constraints**: *Maximum Length*: `60` |
| `NameSuffix` | `string` | Optional | Customer’s name suffix.<br><br>**Constraints**: *Maximum Length*: `60` |
| `Address1` | `string` | Optional | First line of the billing street address.<br><br>**Constraints**: *Maximum Length*: `60` |
| `Address2` | `string` | Optional | Second line of the billing street address.<br><br>**Constraints**: *Maximum Length*: `60` |
| `Locality` | `string` | Optional | City of the billing address.<br><br>**Constraints**: *Maximum Length*: `50` |
| `PostalCode` | `string` | Optional | Postal code for the billing address. The postal code must consist of 5 to 9 digits.<br>When the billing country is the U.S., the 9-digit postal code must follow this format:<br>[5 digits][dash][4 digits]<br>Example: 12345-6789<br>When the billing country is Canada, the 6-digit postal code must follow this format:<br>[alpha][numeric][alpha][space][numeric][alpha][numeric]<br>Example: A1B 2C3<br><br>**Constraints**: *Maximum Length*: `10` |
| `AdministrativeArea` | `string` | Optional | State or province of the billing address. Use the State, Province, and Territory Codes for the United States and Canada.<br><br>**Constraints**: *Maximum Length*: `2` |
| `Country` | `string` | Optional | Country of the billing address. Use the two-character ISO Standard Country Codes.<br><br>**Constraints**: *Maximum Length*: `20` |
| `Email` | `string` | Optional | Customer's email address.<br><br>**Constraints**: *Maximum Length*: `256` |
| `PhoneNumber` | `string` | Optional | Customer’s phone number.<br><br>It is recommended that you include the country code when the order is from outside the U.S.<br><br>#### Chase Paymentech Solutions<br><br>Optional field.<br><br>#### Credit Mutuel-CIC<br><br>Optional field.<br><br>#### CyberSource through VisaNet<br><br>Credit card networks cannot process transactions that contain non-ASCII characters. CyberSource through VisaNet accepts and stores non-ASCII characters correctly and displays them correctly in reports. However, the limitations of the credit card networks prevent CyberSource through VisaNet from transmitting non-ASCII characters to the credit card networks. Therefore, CyberSource through VisaNet replaces non-ASCII characters with meaningless ASCII characters for transmission to the credit card networks.<br><br>#### For Payouts:<br><br>This field may be sent only for FDC Compass.<br><br>#### OmniPay Direct<br><br>Optional field.<br><br>#### SIX<br><br>Optional field.<br><br>#### TSYS Acquiring Solutions<br><br>Optional field.<br><br>#### Worldpay VAP<br><br>Optional field.<br><br>#### All other processors<br><br>Not used.<br><br>**Constraints**: *Maximum Length*: `15` |
| `VerificationStatus` | `string` | Optional | Whether buyer has verified their identity. Used in case of PayPal transactions.<br><br>Possible Values:<br><br>* VERIFIED<br>* UNVERIFIED |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

BillTo11 billTo11 = new BillTo11
{
    Title = "title2",
    FirstName = "firstName2",
    MiddleName = "middleName0",
    LastName = "lastName6",
    NameSuffix = "nameSuffix8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

