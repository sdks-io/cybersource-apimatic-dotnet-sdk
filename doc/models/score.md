
# Score

*This model accepts additional fields of type object.*

## Structure

`Score`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FactorCodes` | `List<string>` | Optional | - |
| `ModelUsed` | `string` | Optional | Name of the score model used for the transaction. If you did not include a custom model in your request,<br>this field contains the name of CyberSource’s default model.<br><br>For all possible values, see the `score_model_used` field description in the _Decision Manager Using the SCMP API Developer Guide_ on the [CyberSource Business Center.](https://ebc2.cybersource.com/ebc2/) Click **Decision Manager** > **Documentation** > **Guides** > _Decision Manager Using the SCMP API Developer Guide_ (PDF link).<br><br>**Constraints**: *Maximum Length*: `255` |
| `Result` | `string` | Optional | Total score calculated for this order. The value cannot be negative.<br><br>For all possible values, see the `score_score_result` field description in the _Decision Manager Using the SCMP API Developer Guide_ on the [CyberSource Business Center.](https://ebc2.cybersource.com/ebc2/) Click **Decision Manager** > **Documentation** > **Guides** > _Decision Manager Using the SCMP API Developer Guide_ (PDF link).<br><br>**Constraints**: *Maximum Length*: `255` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

Score score = new Score
{
    FactorCodes = new List<string>
    {
        "factorCodes4",
        "factorCodes5",
        "factorCodes6",
    },
    ModelUsed = "modelUsed0",
    Result = "result6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

