
# Token Information 6

*This model accepts additional fields of type object.*

## Structure

`TokenInformation6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransientToken` | `string` | Optional | A temporary ID that represents the customer's payment data (which is securely stored in Visa Data Centers). Flex<br>Microform generates this ID and sets it to expire within 15 minutes from when the ID is generated or until the<br>first payment authorization is carried out (whichever occurs first).<br><br>Valid value for the ID is a 64-character, alphanumeric string.<br><br>Example: 1D08M4YB968R1F7YVL4TBBKYVNRIR02VZFH9CBYSQIJJXORPI1NK5C98D7F6EB53 |
| `Jti` | `string` | Optional | TMS Transient Token, 64 hexadecimal id value representing captured payment credentials (including Sensitive Authentication Data, e.g. CVV).<br><br>**Constraints**: *Maximum Length*: `64` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TokenInformation6 tokenInformation6 = new TokenInformation6
{
    TransientToken = "transientToken4",
    Jti = "jti4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

