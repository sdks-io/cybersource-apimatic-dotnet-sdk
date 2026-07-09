
# Service

*This model accepts additional fields of type object.*

## Structure

`Service`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CategoryCode` | `string` | Optional | Category code for the ancillary service that is provided. Obtain the codes from the International<br>Air Transport Association (IATA).<br>**Note** `#` is either 0, 1, 2, or 3.<br>**Important** This field is required in the U.S. in order for you to qualify for either the custom<br>payment service (CPS) or the electronic interchange reimbursement fee (EIRF)program.<br>Format: English characters only.<br>Optional request field for ancillary services.<br><br>**Constraints**: *Maximum Length*: `4` |
| `SubCategoryCode` | `string` | Optional | Subcategory code for the ancillary service category. Obtain the codes from the International<br>Air Transport Association (IATA).<br>**Note** `#` is either 0, 1, 2, or 3.<br>Format  English characters only.<br>Optional request field for ancillary services.<br><br>**Constraints**: *Maximum Length*: `4` |
| `FeeAmount` | `string` | Optional | This field contains the fee amount. This value cannot be negative.<br>You can include a decimal point (.), but no other special characters.<br>Format: String, 15 characters maximum.<br>Optional field for ancillary services.<br><br>**Constraints**: *Maximum Length*: `15` |
| `FeeCode` | `string` | Optional | This field contains the ancillary fee code.<br>Format: Alphanumeric, 4 characters maximum.<br>Optional field for ancillary services.<br><br>**Constraints**: *Maximum Length*: `4` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Service service = new Service
{
    CategoryCode = "categoryCode0",
    SubCategoryCode = "subCategoryCode2",
    FeeAmount = "feeAmount6",
    FeeCode = "feeCode8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

