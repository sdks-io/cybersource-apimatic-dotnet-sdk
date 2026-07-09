
# Customer Account

*This model accepts additional fields of type object.*

## Structure

`CustomerAccount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `LastChangeDate` | `string` | Optional | Date the cardholder’s account was last changed.<br>This includes changes to the billing or shipping address, new payment accounts or new users added.<br>Recommended for Discover ProtectBuy.<br><br>**Constraints**: *Maximum Length*: `10` |
| `CreationHistory` | `string` | Optional | The values from the enum can be:<br><br>- GUEST<br>- NEW_ACCOUNT<br>- EXISTING_ACCOUNT |
| `ModificationHistory` | `string` | Optional | This field is applicable only in case of EXISTING_ACCOUNT in creationHistory. Possible values:<br><br>- ACCOUNT_UPDATED_NOW<br>- ACCOUNT_UPDATED_PAST |
| `PasswordHistory` | `string` | Optional | This only applies for EXISTING_ACCOUNT in creationHistory.<br>The values from the enum can be:<br><br>- PASSWORD_CHANGED_NOW<br>- PASSWORD_CHANGED_PAST<br>- PASSWORD_NEVER_CHANGED |
| `CreateDate` | `string` | Optional | Date the cardholder opened the account.<br>Recommended for Discover ProtectBuy.<br>This only applies for EXISTING_ACCOUNT in creationHistory.<br><br>**Constraints**: *Maximum Length*: `10` |
| `PasswordChangeDate` | `string` | Optional | Date the cardholder last changed or reset password on account.<br>Recommended for Discover ProtectBuy.<br>This only applies for PASSWORD_CHANGED_PAST in passwordHistory.<br><br>**Constraints**: *Maximum Length*: `10` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

CustomerAccount customerAccount = new CustomerAccount
{
    LastChangeDate = "lastChangeDate8",
    CreationHistory = "creationHistory6",
    ModificationHistory = "modificationHistory0",
    PasswordHistory = "passwordHistory6",
    CreateDate = "createDate2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

