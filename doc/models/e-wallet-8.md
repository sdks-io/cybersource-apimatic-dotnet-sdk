
# E Wallet 8

*This model accepts additional fields of type object.*

## Structure

`EWallet8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountId` | `string` | Optional | The ID of the customer, passed in the return_url field by PayPal after customer approval.<br><br>**Constraints**: *Maximum Length*: `26` |
| `FundingSource` | `string` | Optional | Payment mode for the authorization or order transaction.  INSTANT_TRANSFER  MANUAL_BANK_TRANSFER  DELAYED_TRANSFER  ECHECK  UNRESTRICTED (default)—this value is available only when configured by PayPal for the merchant. INSTANT<br><br>**Constraints**: *Maximum Length*: `30` |
| `FundingSourceSale` | `string` | Optional | Payment method for the unit purchase.<br>Possible values:<br><br>- `UNRESTRICTED (default)—this value is only available if configured by PayPal for the merchant.`<br>- `INSTANT`<br><br>**Constraints**: *Maximum Length*: `30` |
| `UserName` | `string` | Optional | The Venmo user name chosen by the user, also known as a Venmo handle. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

EWallet8 eWallet8 = new EWallet8
{
    AccountId = "accountId6",
    FundingSource = "fundingSource0",
    FundingSourceSale = "fundingSourceSale2",
    UserName = "userName8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

