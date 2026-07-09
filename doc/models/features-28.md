
# Features 28

*This model accepts additional fields of type object.*

## Structure

`Features28`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountFundingSource` | `string` | Optional | This field contains the account funding source.<br>Possible values:<br><br>- `CREDIT`<br>- `DEBIT`<br>- `PREPAID`<br>- `DEFERRED DEBIT`<br>- `CHARGE`<br><br>**Constraints**: *Maximum Length*: `20` |
| `AccountFundingSourceSubType` | `string` | Optional | This field contains the type of prepaid card.<br>Possible values:<br><br>- `Reloadable`<br>- `Non-reloadable`<br><br>**Constraints**: *Maximum Length*: `20` |
| `CardProduct` | `string` | Optional | This field contains the type of issuer product.<br>Example values:<br><br>- Visa Classic<br>- Visa Signature<br>- Visa Infinite<br><br>**Constraints**: *Maximum Length*: `50` |
| `MessageType` | `string` | Optional | This field contains the type of BIN based authentication.<br>Possible values:<br><br>- `S`: Single Message<br>- `D`: Dual Message<br><br>**Constraints**: *Maximum Length*: `1` |
| `AcceptanceLevel` | `string` | Optional | This field contains the acceptance level of the PAN.<br>Possible values:<br><br>- `0` : Normal<br>- `1` : Monitor<br>- `2` : Refuse<br>- `3` : Not Allowed<br>- `4` : Private<br>- `5` : Test<br><br>**Constraints**: *Maximum Length*: `2` |
| `CardPlatform` | `string` | Optional | This field contains the type of card platform.<br>Possible values:<br><br>- `BUSINESS`<br>- `CONSUMER`<br>- `COMMERCIAL`<br>- `GOVERNMENT`<br><br>**Constraints**: *Maximum Length*: `20` |
| `ComboCard` | `string` | Optional | This field indicates the type of combo card.<br>Possible values:<br><br>- 0 (Not a combo card)<br>- 1 (Credit and Prepaid Combo card)<br>- 2 (Credit and Debit Combo card)<br><br>**Constraints**: *Maximum Length*: `1` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Features28 features28 = new Features28
{
    AccountFundingSource = "accountFundingSource6",
    AccountFundingSourceSubType = "accountFundingSourceSubType2",
    CardProduct = "cardProduct4",
    MessageType = "messageType0",
    AcceptanceLevel = "acceptanceLevel4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

