
# Third Party Token 1

*This model accepts additional fields of type object.*

## Structure

`ThirdPartyToken1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Source` | `string` | Optional | This field identifies the third party that provided the Third Party Token identification value.<br><br>**Constraints**: *Maximum Length*: `64` |
| `Id` | `string` | Optional | When a third party is being used for tokenization, this field contains the token ID. See tokenInformation.thirdPartyToken.source to identify the provider.<br><br>**Constraints**: *Maximum Length*: `16` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ThirdPartyToken1 thirdPartyToken1 = new ThirdPartyToken1
{
    Source = "source2",
    Id = "id6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

