
# Report Preferences

Report Preferences

*This model accepts additional fields of type object.*

## Structure

`ReportPreferences`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SignedAmounts` | `bool?` | Optional | Indicator to determine whether negative sign infront of amount for all refunded transaction |
| `FieldNameConvention` | `string` | Optional | Specify the field naming convention to be followed in reports (applicable to only csv report formats)<br><br>Valid values:<br><br>- SOAPI<br>- SCMP |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ReportPreferences reportPreferences = new ReportPreferences
{
    SignedAmounts = false,
    FieldNameConvention = "fieldNameConvention8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

