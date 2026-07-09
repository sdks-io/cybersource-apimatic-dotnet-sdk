
# E Wallet 5

*This model accepts additional fields of type object.*

## Structure

`EWallet5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | Valid Values:<br><br>- CreditCard<br>- BankTransfer<br>- MobileTransfer<br>- KakaoMoney<br>- NaverPayPoint<br><br>**Constraints**: *Maximum Length*: `30` |
| `FundingSource` | `string` | Optional | Valid Values:<br><br>- PAYCO<br>- Kakaopay<br>- NaverPay<br>- SSG Pay<br>- L.Pay<br>- Apple Pay<br>- TOSS Pay<br>- Samsung Pay<br><br>**Constraints**: *Maximum Length*: `30` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

EWallet5 eWallet5 = new EWallet5
{
    Name = "name8",
    FundingSource = "fundingSource8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

