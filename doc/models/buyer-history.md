
# Buyer History

*This model accepts additional fields of type object.*

## Structure

`BuyerHistory`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CustomerAccount` | [`CustomerAccount`](../../doc/models/customer-account.md) | Optional | - |
| `AccountHistory` | [`AccountHistory`](../../doc/models/account-history.md) | Optional | - |
| `AccountPurchases` | `int?` | Optional | Number of purchases with this cardholder account during the previous six months.<br>Recommended for Discover ProtectBuy. |
| `AddCardAttempts` | `int?` | Optional | Number of add card attempts in the last 24 hours.<br>Recommended for Discover ProtectBuy. |
| `PriorSuspiciousActivity` | `bool?` | Optional | Indicates whether the merchant experienced suspicious activity (including previous fraud) on the account.<br>Recommended for Discover ProtectBuy. |
| `PaymentAccountHistory` | `string` | Optional | This only applies for NEW_ACCOUNT and EXISTING_ACCOUNT in creationHistory. Possible values are:<br><br>- PAYMENT_ACCOUNT_EXISTS<br>- PAYMENT_ACCOUNT_ADDED_NOW |
| `PaymentAccountDate` | `int?` | Optional | Date applicable only for PAYMENT_ACCOUNT_EXISTS in paymentAccountHistory |
| `TransactionCountDay` | `int?` | Optional | Number of transaction (successful or abandoned) for this cardholder account within the last 24 hours.<br>Recommended for Discover ProtectBuy. |
| `TransactionCountYear` | `int?` | Optional | Number of transaction (successful or abandoned) for this cardholder account within the last year.<br>Recommended for Discover ProtectBuy. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

BuyerHistory buyerHistory = new BuyerHistory
{
    CustomerAccount = new CustomerAccount
    {
        LastChangeDate = "lastChangeDate8",
        CreationHistory = "creationHistory6",
        ModificationHistory = "modificationHistory0",
        PasswordHistory = "passwordHistory6",
        CreateDate = "createDate2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    AccountHistory = new AccountHistory
    {
        FirstUseOfShippingAddress = false,
        ShippingAddressUsageDate = "shippingAddressUsageDate0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    AccountPurchases = 26,
    AddCardAttempts = 170,
    PriorSuspiciousActivity = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

