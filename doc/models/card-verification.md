
# Card Verification

Contains card verification control flags for transaction-level verification settings.

*This model accepts additional fields of type object.*

## Structure

`CardVerification`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CheckAvs` | `string` | Optional | Verification control flag to opt-in or opt-out of Address Verification Service (AVS) for a transaction.<br><br>Possible values:<br><br>- `Y`: Enable AVS verification for this transaction<br>- `N`: Disable AVS verification for this transaction<br><br>#### Used by<br><br>**Authorization**<br>Optional field for controlling AVS verification at the transaction level.<br><br>#### API Ticket<br><br>ACCAPI-2156<br><br>**Constraints**: *Maximum Length*: `1` |
| `CheckAni` | `string` | Optional | Verification control flag to opt-in or opt-out of Address Name Inquiry (ANI) for a transaction.<br><br>Possible values:<br><br>- `Y`: Enable ANI verification for this transaction<br>- `N`: Disable ANI verification for this transaction<br><br>#### Used by<br><br>**Authorization**<br>Optional field for controlling ANI verification at the transaction level.<br><br>#### API Ticket<br><br>ACCAPI-2156<br><br>**Constraints**: *Maximum Length*: `1` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

CardVerification cardVerification = new CardVerification
{
    CheckAvs = "checkAVS6",
    CheckAni = "checkANI8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

