
# E Wallet 9

*This model accepts additional fields of type object.*

## Structure

`EWallet9`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FundingSource` | `string` | Optional | Payment method for the unit purchase.<br>Possible values:<br>UNRESTRICTED (default)—this value is<br>available only when configured by PayPal<br>for the merchant.<br>INSTANT.<br><br>**Constraints**: *Maximum Length*: `30` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

EWallet9 eWallet9 = new EWallet9
{
    FundingSource = "fundingSource8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

