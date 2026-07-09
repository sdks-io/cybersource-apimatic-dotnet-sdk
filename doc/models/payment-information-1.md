
# Payment Information 1

*This model accepts additional fields of type object.*

## Structure

`PaymentInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Card` | [`Card1`](../../doc/models/card-1.md) | Optional | - |
| `TokenizedCard` | [`TokenizedCard1`](../../doc/models/tokenized-card-1.md) | Optional | - |
| `TokenizedPaymentMethod` | [`TokenizedPaymentMethod1`](../../doc/models/tokenized-payment-method-1.md) | Optional | - |
| `AccountFeatures` | [`AccountFeatures`](../../doc/models/account-features.md) | Optional | - |
| `Bank` | [`Bank1`](../../doc/models/bank-1.md) | Optional | - |
| `Customer` | [`Customer`](../../doc/models/customer.md) | Optional | - |
| `PaymentInstrument` | [`PaymentInstrument`](../../doc/models/payment-instrument.md) | Optional | - |
| `InstrumentIdentifier` | [`InstrumentIdentifier2`](../../doc/models/instrument-identifier-2.md) | Optional | - |
| `ShippingAddress` | [`ShippingAddress`](../../doc/models/shipping-address.md) | Optional | - |
| `Scheme` | `string` | Optional | Subtype of card account. This field can contain one of the following values:<br><br>- Maestro International<br>- Maestro UK Domestic<br>- MasterCard Credit<br>- MasterCard Debit<br>- Visa Credit<br>- Visa Debit<br>- Visa Electron<br><br>**Note** Additional values may be present.<br><br>**Constraints**: *Maximum Length*: `255` |
| `Bin` | `string` | Optional | Credit card BIN (the first six digits of the credit card).Derived either from the `cc_bin` request field<br>or from the first six characters of the `customer_cc_num` field.<br><br>**Constraints**: *Maximum Length*: `255` |
| `AccountType` | `string` | Optional | Type of payment card account. This field can refer to a credit card, debit card, or prepaid card<br>account type.<br><br>**Constraints**: *Maximum Length*: `255` |
| `Issuer` | `string` | Optional | Name of the bank or entity that issued the card account.<br><br>**Constraints**: *Maximum Length*: `255` |
| `BinCountry` | `string` | Optional | Country (two-digit country code) associated with the BIN of the customer’s card used for the payment.<br>Returned if the information is available. Use this field for additional information when reviewing orders.<br>This information is also displayed in the details page of the CyberSource Business Center.<br><br>**Constraints**: *Maximum Length*: `255` |
| `EWallet` | [`EWallet1`](../../doc/models/e-wallet-1.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

PaymentInformation1 paymentInformation1 = new PaymentInformation1
{
    Card = new Card1
    {
        Suffix = "suffix4",
        ExpirationMonth = "expirationMonth4",
        ExpirationYear = "expirationYear0",
        Type = "type4",
        Prefix = "prefix4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    TokenizedCard = new TokenizedCard1
    {
        Prefix = "prefix8",
        Suffix = "suffix0",
        Type = "type0",
        AssuranceLevel = "assuranceLevel6",
        ExpirationMonth = "expirationMonth0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    TokenizedPaymentMethod = new TokenizedPaymentMethod1
    {
        Id = "id0",
        Status = "status2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    AccountFeatures = new AccountFeatures
    {
        AccountType = "accountType8",
        AccountStatus = "accountStatus6",
        Balances = new List<Balance>
        {
            new Balance
            {
                AccountType = "accountType0",
                Amount = "amount2",
                AmountType = "amountType2",
                Currency = "currency0",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            new Balance
            {
                AccountType = "accountType0",
                Amount = "amount2",
                AmountType = "amountType2",
                Currency = "currency0",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            new Balance
            {
                AccountType = "accountType0",
                Amount = "amount2",
                AmountType = "amountType2",
                Currency = "currency0",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        BalanceAmount = "balanceAmount0",
        BalanceAmountType = "balanceAmountType8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Bank = new Bank1
    {
        Account = new Account2
        {
            CorrectedAccountNumber = "correctedAccountNumber4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        CorrectedRoutingNumber = "correctedRoutingNumber0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

