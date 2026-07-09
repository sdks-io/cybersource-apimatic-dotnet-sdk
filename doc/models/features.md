
# Features

*This model accepts additional fields of type object.*

## Structure

`Features`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountFundingSource` | `string` | Optional | This field contains the account funding source.<br>Possible values:<br><br>- `CREDIT`<br>- `DEBIT`<br>- `PREPAID`<br>- `DEFERRED DEBIT`<br>- `CHARGE`<br><br>**Constraints**: *Maximum Length*: `20` |
| `AccountFundingSourceSubType` | `string` | Optional | This field contains the type of prepaid card.<br>Possible values:<br><br>- `Reloadable`<br>- `Non-reloadable`<br><br>**Constraints**: *Maximum Length*: `20` |
| `CardProduct` | `string` | Optional | This field contains the type of issuer product.<br>Example values:<br><br>- Visa Classic<br>- Visa Signature<br>- Visa Infinite<br><br>**Constraints**: *Maximum Length*: `50` |
| `MessageType` | `string` | Optional | This field contains the type of BIN based authentication.<br>Possible values:<br><br>- `S`: Single Message<br>- `D`: Dual Message<br><br>**Constraints**: *Maximum Length*: `1` |
| `AcceptanceLevel` | `string` | Optional | This field contains the acceptance level of the PAN.<br>Possible values:<br><br>- `0` : Normal<br>- `1` : Monitor<br>- `2` : Refuse<br>- `3` : Not Allowed<br>- `4` : Private<br>- `5` : Test<br><br>**Constraints**: *Maximum Length*: `2` |
| `CardPlatform` | `string` | Optional | This field contains the type of card platform.<br>Possible values:<br><br>- `BUSINESS`<br>- `CONSUMER`<br>- `CORPORATE`<br>- `COMMERCIAL`<br>- `GOVERNMENT`<br><br>**Constraints**: *Maximum Length*: `20` |
| `ComboCard` | `string` | Optional | This field indicates the type of combo card.<br>Possible values:<br><br>- 0 (Not a combo card)<br>- 1 (Credit and Prepaid Combo card)<br>- 2 (Credit and Debit Combo card)<br>- 3 (Prepaid Credit and Prepaid Debit combo card)<br><br>**Constraints**: *Maximum Length*: `1` |
| `CorporatePurchase` | `bool?` | Optional | This field indicates if the instrument can be used for corporate purchasing. This field is only applicable for American Express cards.<br>Possible values:<br><br>- `true`<br>- `false` |
| `HealthCard` | `bool?` | Optional | This field indicates if the BIN is for healthcare (HSA/FSA). Currently, this field is only supported for Visa BINs.<br>Possible values:<br><br>- `true`<br>- `false` |
| `SharedBin` | `bool?` | Optional | This field indicates if the BIN is shared by multiple issuers<br>Possible values:<br><br>- `true`<br>- `false` |
| `PosDomesticOnly` | `bool?` | Optional | This field indicates if the BIN is valid only for POS domestic usage.<br>Possible values:<br><br>- `true`<br>- `false` |
| `GamblingAllowed` | `bool?` | Optional | This field indicates if gambling transactions are allowed on the BIN.<br>Possible values:<br><br>- `true`<br>- `false` |
| `CommercialCardLevel2` | `bool?` | Optional | This field indicates if a transaction on the instrument qualifies for level 2 interchange rates.<br>Possible values:<br><br>- `true`<br>- `false` |
| `CommercialCardLevel3` | `bool?` | Optional | This field indicates if a transaction on the instrument qualifies for level 3 interchange rates.<br>Possible values:<br><br>- `true`<br>- `false` |
| `ExemptBin` | `bool?` | Optional | This field indicates if a transaction on the instrument qualifies for government exempt interchange fee.<br>Possible values:<br><br>- `true`<br>- `false` |
| `AccountLevelManagement` | `bool?` | Optional | This field indicates if the BIN participates in Account Level Management (ALM).<br>Possible values:<br><br>- `true`<br>- `false` |
| `OnlineGamblingBlock` | `bool?` | Optional | This field indicates if online gambling is blocked on the BIN.<br>Possible values:<br><br>- `true`<br>- `false` |
| `AutoSubstantiation` | `bool?` | Optional | This field indicates if auto-substantiation is enabled on the BIN.<br>Possible values:<br><br>- `true`<br>- `false` |
| `FlexCredential` | `bool?` | Optional | This field indicates if the instrument is a flex credential.<br>Possible values:<br><br>- `true`<br>- `false` |
| `ProductId` | `string` | Optional | This field contains the Visa-assigned product identifier associated with the BIN. This field is only supported for Visa BINs.<br>Example values:<br><br>- Q4<br>- P<br>- AX |
| `ProductIdSubtype` | `string` | Optional | This field contains the Visa-assigned product subtype identifier associated with the BIN. This field is only supported for Visa BINs.<br>Example values:<br><br>- BB<br>- EX<br>- L2<br>- C2 |
| `ThreeDsSupport` | `bool?` | Optional | This field indicates if the payment instrument supports 3D Secure authentication.<br>Possible values:<br><br>- `true`<br>- `false` |
| `SiEligible` | `bool?` | Optional | This field indicates if the payment instrument is eligible for Standing Instructions (recurring payments).<br>Possible values:<br><br>- `true`<br>- `false` |
| `EmiEligible` | `bool?` | Optional | This field indicates if the payment instrument is eligible for Equated Monthly Installments (EMI).<br>Possible values:<br><br>- `true`<br>- `false` |
| `FleetCard` | `bool?` | Optional | This field indicates if the BIN is designated for fuel/fleet usage. These specialized BINs support additional Level2/Level 3 transaction data.<br>Possible values:<br><br>- `true`<br>- `false` |
| `AtmEnabled` | `bool?` | Optional | This field indicates if the payment instrument is enabled for ATM usage.<br>Possible values:<br><br>- `true`<br>- `false` |
| `PosEnabled` | `bool?` | Optional | This field indicates if the payment instrument is enabled for POS usage.<br>Possible values:<br><br>- `true`<br>- `false` |
| `EcomEnabled` | `bool?` | Optional | This field indicates if the payment instrument is enabled for ECOM usage.<br>Possible values:<br><br>- `true`<br>- `false` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Features features = new Features
{
    AccountFundingSource = "accountFundingSource0",
    AccountFundingSourceSubType = "accountFundingSourceSubType6",
    CardProduct = "cardProduct8",
    MessageType = "messageType6",
    AcceptanceLevel = "acceptanceLevel8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

