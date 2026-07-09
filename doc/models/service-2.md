
# Service 2

*This model accepts additional fields of type object.*

## Structure

`Service2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CategoryCode` | `string` | Optional | Category code for the ancillary service that is provided. Obtain the codes from the International<br>Air Transport Association (IATA).<br>**Note** `#` is either 0, 1, 2, or 3.<br>**Important** This field is required in the U.S. in order for you to qualify for either the custom<br>payment service (CPS) or the electronic interchange reimbursement fee (EIRF)program.<br>Format: English characters only.<br>Optional request field for ancillary services.<br><br>**Constraints**: *Maximum Length*: `4` |
| `SubCategoryCode` | `string` | Optional | Subcategory code for the ancillary service category. Obtain the codes from the International<br>Air Transport Association (IATA).<br>**Note** `#` is either 0, 1, 2, or 3.<br>Format  English characters only.<br>Optional request field for ancillary services.<br><br>**Constraints**: *Maximum Length*: `4` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Service2 service2 = new Service2
{
    CategoryCode = "categoryCode6",
    SubCategoryCode = "subCategoryCode8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

