
# Initiator 34

*This model accepts additional fields of type object.*

## Structure

`Initiator34`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional | This field indicates whether the transaction is a merchant-initiated transaction or customer-initiated transaction.<br><br>Valid values:<br><br>- **customer**<br>- **merchant** |
| `CredentialStoredOnFile` | `string` | Optional | Indicates to the issuing bank two things:<br><br>- The merchant has received consent from the cardholder to store their card details on file<br>- The merchant wants the issuing bank to check out the card details before the merchant initiates their first transaction for this cardholder.<br>  The purpose of the merchant-initiated transaction is to ensure that the cardholder’s credentials are valid (that the card is not stolen or has restrictions) and that the card details are good to be stored on the merchant’s file for future transactions.<br><br>Valid values:<br><br>- `Y` means merchant will use this transaction to store payment credentials for follow-up merchant-initiated transactions.<br>- `N` means merchant will not use this transaction to store payment credentials for follow-up merchant-initiated transactions.<br><br>**NOTE:** The value for this field does not correspond to any data in the TC 33 capture file5.<br><br>This field is supported only for Visa transactions on CyberSource through VisaNet. |
| `StoredCredentialUsed` | `string` | Optional | Indicates to an issuing bank whether a merchant-initiated transaction came from a card that was already stored on file.<br><br>Possible values:<br><br>- **Y** means the merchant-initiated transaction came from a card that was already stored on file.<br>- **N**  means the merchant-initiated transaction came from a card that was not stored on file. |
| `MerchantInitiatedTransaction` | [`MerchantInitiatedTransactionObject`](../../doc/models/merchant-initiated-transaction-object.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Initiator34 initiator34 = new Initiator34
{
    Type = "type2",
    CredentialStoredOnFile = "credentialStoredOnFile2",
    StoredCredentialUsed = "storedCredentialUsed6",
    MerchantInitiatedTransaction = new MerchantInitiatedTransactionObject
    {
        Reason = "reason4",
        PreviousTransactionId = "previousTransactionId8",
        OriginalAuthorizedAmount = "originalAuthorizedAmount2",
        AgreementId = "agreementId2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

