
# Response Insights

*This model accepts additional fields of type object.*

## Structure

`ResponseInsights`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Category` | `string` | Optional | Categorization of response message from processor<br><br>Possible Values:<br><br>- `ISSUER_WILL_NEVER_APPROVE`<br>- `ISSUER_CANNOT_APPROVE_AT_THIS_TIME`<br>- `ISSUER_CANNOT_APPROVE_WITH_THESE_DETAILS`<br>- `GENERIC_ERROR`<br>- `PAYMENT_INSIGHTS_INTERNAL_ERROR`<br>- `OTHERS`<br>- `PAYMENT_INSIGHTS_RESPONSE_CATEGORY_MATCH_NOT_FOUND`<br><br>**Constraints**: *Maximum Length*: `60` |
| `CategoryCode` | `string` | Optional | Categorization Code of response message from processor<br><br>Possible Values:<br><br>- `01` : ISSUER_WILL_NEVER_APPROVE<br>- `02` : ISSUER_CANNOT_APPROVE_AT_THIS_TIME<br>- `03` : ISSUER_CANNOT_APPROVE_WITH_THESE_DETAILS<br>- `04` : GENERIC_ERROR<br>- `97` : PAYMENT_INSIGHTS_INTERNAL_ERROR<br>- `98` : OTHERS<br>- `99` : PAYMENT_INSIGHTS_RESPONSE_CATEGORY_MATCH_NOT_FOUND<br><br>**Constraints**: *Maximum Length*: `2` |
| `ProcessorRawName` | `string` | Optional | Raw name of the processor used for the transaction processing, especially useful during acquirer swing to see<br>which processor transaction settled with<br><br>**Constraints**: *Maximum Length*: `40` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ResponseInsights responseInsights = new ResponseInsights
{
    Category = "category2",
    CategoryCode = "categoryCode4",
    ProcessorRawName = "processorRawName4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

