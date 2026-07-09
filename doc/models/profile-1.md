
# Profile 1

*This model accepts additional fields of type object.*

## Structure

`Profile1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | Name of the active profile chosen by the profile selector. If no profile selector exists,<br>the default active profile is chosen.<br><br>**Note** By default, your default profile is the active profile, or the Profile Selector chooses the active profile. Use this field<br>only if you want to specify the name of a different profile. The passed-in profile will then become the active profile.<br><br>**Constraints**: *Maximum Length*: `30` |
| `DesinationQueue` | `string` | Optional | Name of the queue where orders that are not automatically accepted are sent.<br><br>**Constraints**: *Maximum Length*: `255` |
| `SelectorRule` | `string` | Optional | Name of the profile selector rule that chooses the profile to use for the<br>transaction. If no profile selector exists, the value is Default Active Profile.<br><br>**Constraints**: *Maximum Length*: `255` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Profile1 profile1 = new Profile1
{
    Name = "name2",
    DesinationQueue = "desinationQueue8",
    SelectorRule = "selectorRule0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

