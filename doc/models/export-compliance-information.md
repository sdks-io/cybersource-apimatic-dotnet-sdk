
# Export Compliance Information

*This model accepts additional fields of type object.*

## Structure

`ExportComplianceInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AddressOperator` | `string` | Optional | Parts of the customer’s information that must match with an entry in the DPL (denied parties list)<br>before a match occurs. This field can contain one of the following values:<br><br>- AND: (default) The customer’s name or company and the customer’s address must appear in the database.<br>- OR: The customer’s name must appear in the database.<br>- IGNORE: You want the service to detect a match only of the customer’s name or company but not of the address. |
| `Weights` | [`Weights`](../../doc/models/weights.md) | Optional | - |
| `SanctionLists` | `List<string>` | Optional | Use this field to specify which list(s) you want checked with the request.<br>The reply will include the list name as well as the response data.<br>To check against multiple lists, enter multiple list codes separated by a caret (^).<br>For more information, see "Restricted and Denied Parties List," page 68.<br><br>**Constraints**: *Maximum Length*: `255` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ExportComplianceInformation exportComplianceInformation = new ExportComplianceInformation
{
    AddressOperator = "addressOperator8",
    Weights = new Weights
    {
        Address = "address2",
        Company = "company4",
        Name = "name6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    SanctionLists = new List<string>
    {
        "sanctionLists9",
        "sanctionLists0",
        "sanctionLists1",
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

