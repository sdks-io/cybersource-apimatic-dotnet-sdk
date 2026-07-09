
# Clearing Information

*This model accepts additional fields of type object.*

## Structure

`ClearingInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AuthorizationCharacteristicsIndicator` | `string` | Optional | This field contains the code used by the acquirer to request CPS qualification.<br>If applicable, V.I.P. changes the code to reflect the results of its CPS evaluation.<br>Use this field only for clearing with your acquirer.<br><br>**Constraints**: *Maximum Length*: `1` |
| `AccountfundingSource` | `string` | Optional | This field contains the product account funding source value from Visa required for Clearing.<br>Use this field only for clearing with your acquirer.<br><br>Possible values:<br><br>- C (Credit)<br>- D (Debit)<br>- H (Charge)<br>- P (Prepaid)<br>- R (Deferred debit)<br><br>**Constraints**: *Maximum Length*: `1` |
| `CardholderIdMethod` | `string` | Optional | This 1-digit code identifies the cardholder identification method used for a transaction.<br>Use this field only for clearing with your acquirer.<br><br>Possible values:<br><br>- 0 - Not specified<br>- 1 - Signature<br>- 2 - Online PIN<br>- 3 - Unattended terminal, no PIN pad<br>- 4 - Mail/Telephone/Electronic Commerce<br><br>**Constraints**: *Maximum Length*: `1` |
| `MarketSpecificDataIdentifier` | `string` | Optional | This field contains the industry for which market-specific data has been provided.<br>Use this field only for clearing with your acquirer.<br><br>Possible values:<br><br>- A: Auto Rental<br>- B: Bill Payment<br>- E: Electronic commerce transaction aggregation<br>- H: Hotel<br>- J: B2B invoice payments<br>- M: Healthcare (medical)<br>- N: Failed Market-Specific Data edit, or not applicable<br>- T: Transit (in healthcare transactions only)<br>- X: Extended Authorization<br><br>**Constraints**: *Maximum Length*: `1` |
| `PosEntryMode` | `string` | Optional | This field contains a 4-digit code indicating the method used to enter the account number<br>and card expiration date and, if an electronic terminal is used, the capability of the terminal to capture online PINs for<br>transactions processed through VisaNet.<br>Use this field only for clearing with your acquirer.<br><br>Possible Values:<br><br>Positions 1-2: PAN and Date Entry Mode<br><br>- 00 - Unknown or terminal not used.<br>- 01 - Manual (key entry).<br>- 02 - Visa: Magnetic stripe read; CVV checking may not be possible. PLUS: Track 2 contents read, but transaction not eligible for CVV checking.<br>- 03 - Optical code<br>- 04 - Reserved for future use.<br>- 05 - Contact integrated circuit card read using VSDC chip data rules; Online CAM authentication method; iCVV checking possible.<br>- 06 - Reserved for future use.<br>- 07 - Contactless device-read-originated using qVSDC chip data rules; Online CAM authentication method; iCVV checking possible.<br>- 10 - Credential on file: Transaction initiated using a credential that has previously been stored on file.<br>- 90 - Magnetic stripe read and exact content of Track 1 or Track 2 included (CVV check possible).<br>- 91 - Contactless device-read-originated using magnetic stripe data rules; dCVV checking is possible; Online CAM checking possible for MSD CVN 17 only.<br>- 95 - Integrated circuit card read; CVV or iCVV checking may not be possible.<br><br>Position 3: PIN Entry Capability<br><br>- 0 - Unknown.<br>- 1 - Indicates terminal can accept and forward online PINs.<br>- 2 - Indicates terminal cannot accept and forward online PINs.<br>- 8 - Terminal PIN pad down.<br>- 9 - Reserved for future use.<br><br>Position 4: Fill<br><br>- 0 - Unused.<br><br>**Constraints**: *Maximum Length*: `4` |
| `ElectronicCommerceIndicator` | `string` | Optional | This field contains 2-digit code that identifies the level of<br>security used in an electronic commerce transaction over an open network (for example, the Internet) or the type of mail or telephone order.<br>Use this field only for clearing with your acquirer.<br><br>Possible values:<br><br>- 00 - Not applicable<br>- 01 - Single transaction of a mail/phone order<br>- 02 - Recurring transaction<br>- 03 - Installment payment<br>- 04 - Unknown classification<br>- 05 - Secure electronic commerce transaction<br>- 06 - Non-authenticated security transaction at a 3-D Secure-capable merchant, and merchant attempted to authenticate the cardholder using 3-D Secure<br>- 07 - Non-authenticated Security Transaction<br>- 08 - Non-secure transaction<br><br>**Constraints**: *Maximum Length*: `2` |
| `SpendQualifiedIndicator` | `string` | Optional | This field is determined using the point-of-sale spend history and the defined<br>product-level spend requirement for the country of issuance.<br>Use this field only for clearing with your acquirer.<br><br>Possible values:<br><br>- Space - Spend-processing does not apply.<br>- B - Base spend-assessment threshold defined by Visa has been met.<br>- N - Spend-assessment threshold defined by Visa has not been met.<br>- Q - Qualified spend-assessment threshold defined by Visa has been met.<br><br>**Constraints**: *Maximum Length*: `1` |
| `ValidationCode` | `string` | Optional | This field ensures that key fields used in authorization messages match their respective fields in clearing transaction.<br>Use this field only for clearing with your acquirer.<br><br>**Constraints**: *Maximum Length*: `4` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ClearingInformation clearingInformation = new ClearingInformation
{
    AuthorizationCharacteristicsIndicator = "authorizationCharacteristicsIndicator6",
    AccountfundingSource = "accountfundingSource0",
    CardholderIdMethod = "cardholderIdMethod0",
    MarketSpecificDataIdentifier = "marketSpecificDataIdentifier0",
    PosEntryMode = "posEntryMode0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

