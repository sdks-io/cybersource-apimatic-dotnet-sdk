
# Customer 2

*This model accepts additional fields of type object.*

## Structure

`Customer2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PersonalIdResult` | `string` | Optional | Personal identifier result. This field is supported only for Redecard in Brazil for CyberSource Latin<br>American Processing. If you included `buyerInformation.personalIdentification[].ID` in the request, this<br>value indicates whether or not `buyerInformation.personalIdentification[].ID` matched a value in a record<br>on file. Returned only when the personal ID result is returned by the processor.<br><br>Possible values:<br><br>- `Y`: Match<br>- `N`: No match<br>- `K`: Not supported<br>- `U`: Unknown<br>- `Z`: No response returned<br>  **Note** CyberSource Latin American Processing is the name of a specific processing connection that CyberSource supports. In the CyberSource API documentation, CyberSource Latin American Processing does not refer to the general topic of processing in Latin America.The information in this field description is for the specific processing<br>  connection called CyberSource Latin American Processing. It is not for any other Latin American processors that CyberSource supports.<br><br>**Constraints**: *Maximum Length*: `1` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Customer2 customer2 = new Customer2
{
    PersonalIdResult = "personalIdResult4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

