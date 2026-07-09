
# Pull Funds

*This model accepts additional fields of type object.*

## Structure

`PullFunds`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DomesticParticipant` | `string` | Optional | This field indicates if domestic AFTs (pull funds) are allowed.<br>Possible values:<br><br>- `true`<br>- `false`<br><br>**Constraints**: *Maximum Length*: `5` |
| `CrossBorderParticipant` | `string` | Optional | This field indicates if cross-border AFTs (pull funds) are allowed.<br>Possible values:<br><br>- `true`<br>- `false`<br><br>**Constraints**: *Maximum Length*: `5` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PullFunds pullFunds = new PullFunds
{
    DomesticParticipant = "domesticParticipant6",
    CrossBorderParticipant = "crossBorderParticipant6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

