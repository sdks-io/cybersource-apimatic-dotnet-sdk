
# Payout Options 1

*This model accepts additional fields of type object.*

## Structure

`PayoutOptions1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PayoutInquiry` | `string` | Optional | If true then provide attributes related to fund transfer/payouts. If payout information not found then response will have standard account lookup.<br>Possible values:<br><br>- `true`<br>- `false`<br><br>**Constraints**: *Maximum Length*: `5` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PayoutOptions1 payoutOptions1 = new PayoutOptions1
{
    PayoutInquiry = "payoutInquiry2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

