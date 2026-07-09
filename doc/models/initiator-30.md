
# Initiator 30

*This model accepts additional fields of type object.*

## Structure

`Initiator30`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OriginatorInitiatedTransaction` | [`OriginatorInitiatedTransaction`](../../doc/models/originator-initiated-transaction.md) | Optional | - |
| `Type` | `string` | Optional | This field indicates whether the transaction is a originator-initiated transaction or sender-initiated transaction.<br><br>Valid values:<br><br>- `sender`<br>- `originator`<br><br>Conditional field. If value in this field is `originator`, this field is mandatory for originator-initated transactions.<br><br>**Constraints**: *Maximum Length*: `10` |
| `StoredCredentialUsed` | `bool?` | Optional | Indicates to an issuing bank whether an originator-initiated transaction came from a card that was already stored on file.<br><br>Possible values:<br><br>- `True` = originator-initiated transaction came from a card that was already stored on file<br>- `False` =  originator-initiated transaction came from a card that was not stored on file<br><br>Conditional for MITCOF transactions |
| `CredentialStoredOnFile` | `bool?` | Optional | Flag that indicates whether the transaction is the first originator-initiated transaction in a series, which means that the customer initiated the previous transaction.<br><br>Possible values:<br><br>- `True`: First originator-initiated transaction<br>- `False`: Not the first originator-initiated transaction<br><br>Conditional for MITCOF transactions |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Initiator30 initiator30 = new Initiator30
{
    OriginatorInitiatedTransaction = new OriginatorInitiatedTransaction
    {
        OriginalTransactionId = "originalTransactionId0",
        Reason = "reason4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Type = "type8",
    StoredCredentialUsed = false,
    CredentialStoredOnFile = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

