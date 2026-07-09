
# Update Payments

*This model accepts additional fields of type object.*

## Structure

`UpdatePayments`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BillingCyclesToSkip` | `List<int>` | Optional | A list of billing cycles that are marked to be skipped.<br>The payment cannot be added to the list if it is a retry attempt.<br>The payment cannot be added to or removed from the list if it is on the same day as its scheduled processing time. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

UpdatePayments updatePayments = new UpdatePayments
{
    BillingCyclesToSkip = new List<int>
    {
        0,
        1,
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

