
# Report Filters

*This model accepts additional fields of type object.*

## Structure

`ReportFilters`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ApplicationName` | `List<string>` | Optional | - |
| `FirstName` | `List<string>` | Optional | - |
| `LastName` | `List<string>` | Optional | - |
| `Email` | `List<string>` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ReportFilters reportFilters = new ReportFilters
{
    ApplicationName = new List<string>
    {
        "Application.Name8",
    },
    FirstName = new List<string>
    {
        "firstName5",
    },
    LastName = new List<string>
    {
        "lastName3",
        "lastName4",
        "lastName5",
    },
    Email = new List<string>
    {
        "email6",
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

