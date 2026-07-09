
# E Wallet 10

*This model accepts additional fields of type object.*

## Structure

`EWallet10`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FundingSource` | `string` | Optional | Payment mode for the transaction, possible values<br><br>- INSTANT_TRANSFER<br>- MANUAL_BANK_TRANSFER<br>- DELAYED_TRANSFER<br>- ECHECK<br><br>**Constraints**: *Maximum Length*: `24` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

EWallet10 eWallet10 = new EWallet10
{
    FundingSource = "fundingSource8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

