
# Detail 102

*This model accepts additional fields of type object.*

## Structure

`Detail102`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Field` | `string` | Optional | This is the flattened JSON object field name/path that is either missing or invalid.<br><br>**Constraints**: *Maximum Length*: `256` |
| `Reason` | `string` | Optional | Possible reasons for the error.<br><br>Possible values:<br><br>- AUTH_ALREADY_REVERSED<br>- CONTACT_PROCESSOR<br>- DEBIT_CARD_USAGE_LIMIT_EXCEEDED<br>- EXCEEDS_AUTH_AMOUNT<br>- EXCEEDS_CREDIT_LIMIT<br>- EXPIRED_CARD<br>- GENERAL_DECLINE<br>- INSUFFICIENT_FUND<br>- INVALID_CVN<br>- INVALID_DATA<br>- MISSING_AUTH<br>- PARTIAL_APPROVAL<br>- PROCESSOR_DECLINED<br>- SERVER_ERROR<br>- STOLEN_LOST_CARD<br>- SUCCESS<br>- UNAUTHORIZED_CARD<br><br>**Constraints**: *Maximum Length*: `31` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Detail102 detail102 = new Detail102
{
    Field = "field8",
    Reason = "reason0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

