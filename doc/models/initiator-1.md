
# Initiator 1

*This model accepts additional fields of type object.*

## Structure

`Initiator1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `StoredCredentialUsed` | `bool?` | Optional | Indicates to an issuing bank whether a merchant-initiated transaction came from a card that was already stored on file.<br><br>Possible values:<br><br>- **true** means the merchant-initiated transaction came from a card that was already stored on file.<br>- **false**  means the merchant-initiated transaction came from a card that was not stored on file. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Initiator1 initiator1 = new Initiator1
{
    StoredCredentialUsed = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

