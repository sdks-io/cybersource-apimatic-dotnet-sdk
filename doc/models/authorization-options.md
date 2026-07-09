
# Authorization Options

*This model accepts additional fields of type object.*

## Structure

`AuthorizationOptions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PanReturnIndicator` | `string` | Optional | #### Visa Platform Connect<br><br>The field contains the PAN translation indicator for American Express Contactless Transaction. Valid value is<br><br>1- Expresspay Translation, PAN request<br>2- Expresspay Translation, PAN and Expiry date request<br><br>**Constraints**: *Maximum Length*: `1` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AuthorizationOptions authorizationOptions = new AuthorizationOptions
{
    PanReturnIndicator = "panReturnIndicator8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

