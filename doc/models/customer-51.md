
# Customer 51

*This model accepts additional fields of type object.*

## Structure

`Customer51`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CustomerId` | `string` | Required | Unique identifier for the legacy Secure Storage token used in the transaction.<br>When you include this value in your request, many of the fields that are normally required for an authorization or credit<br>become optional.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `Id` | `string` | Optional | Unique identifier for the Customer token used in the transaction.<br>When you include this value in your request, many of the fields that are normally required for an authorization or credit<br>become optional.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Customer51 customer51 = new Customer51
{
    CustomerId = "customerId6",
    Id = "id2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

