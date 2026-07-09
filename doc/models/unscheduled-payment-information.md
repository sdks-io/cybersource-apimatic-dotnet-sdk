
# Unscheduled Payment Information

*This model accepts additional fields of type object.*

## Structure

`UnscheduledPaymentInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional | Indicates the type of unscheduled payment. This field is required for unscheduled payments CIT/MIT Possible values:<br>1: First unscheduled transaction.<br>2: Subsequent unscheduled transaction.<br><br>**Constraints**: *Maximum Length*: `1` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

UnscheduledPaymentInformation unscheduledPaymentInformation = new UnscheduledPaymentInformation
{
    Type = "type2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

