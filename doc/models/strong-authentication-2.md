
# Strong Authentication 2

*This model accepts additional fields of type object.*

## Structure

`StrongAuthentication2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AuthenticationIndicator` | `string` | Optional | Indicates the type of Authentication request<br><br>01 - Payment transaction<br><br>02 - Recurring transaction<br><br>03 - Installment transaction<br><br>04 - Add card<br><br>05 - Maintain card<br><br>06 - Cardholder verification as part of EMV token ID and V<br><br>**Constraints**: *Maximum Length*: `2` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

StrongAuthentication2 strongAuthentication2 = new StrongAuthentication2
{
    AuthenticationIndicator = "authenticationIndicator4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

