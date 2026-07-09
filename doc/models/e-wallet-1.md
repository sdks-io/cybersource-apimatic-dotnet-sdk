
# E Wallet 1

*This model accepts additional fields of type object.*

## Structure

`EWallet1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FundingSource` | `string` | Optional | Payment mode for the reference transaction.<br>Possible values:<br><br>- `INSTANT_TRANSFER`<br>- `MANUAL_BANK_TRANSFER`<br>- `DELAYED_TRANSFER`<br>- `ECHECK`<br><br>**Constraints**: *Maximum Length*: `30` |
| `AccountId` | `string` | Optional | The ID of the customer, passed in the return_url field by PayPal after customer approval.<br><br>**Constraints**: *Maximum Length*: `30` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

EWallet1 eWallet1 = new EWallet1
{
    FundingSource = "fundingSource4",
    AccountId = "accountId0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

