
# Follow on Transaction Buyer Information

*This model accepts additional fields of type object.*

## Structure

`FollowOnTransactionBuyerInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CompanyTaxId` | `string` | Optional | Company’s tax identifier. This is only used for eCheck service.<br><br>**Constraints**: *Maximum Length*: `9` |
| `Currency` | `string` | Optional | Currency used for the order. Use the three-character I[ISO Standard Currency Codes.](http://apps.cybersource.com/library/documentation/sbc/quickref/currencies.pdf)<br><br>For an authorization reversal (`reversalInformation`) or a capture (`processingOptions.capture` is set to `true`), you must use the same currency that you used in your payment authorization request.<br><br>#### DCC for First Data<br><br>Your local currency. For details, see the `currency` field description in [Dynamic Currency Conversion For First Data Using the SCMP API](http://apps.cybersource.com/library/documentation/dev_guides/DCC_FirstData_SCMP/DCC_FirstData_SCMP_API.pdf).<br><br>**Constraints**: *Maximum Length*: `3` |
| `DateOfBirth` | `DateTime?` | Optional | Date of birth of the customer. Format: YYYY-MM-DD |
| `PersonalIdentification` | [`List<PersonalIdentification9>`](../../doc/models/personal-identification-9.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

FollowOnTransactionBuyerInformation followOnTransactionBuyerInformation = new FollowOnTransactionBuyerInformation
{
    CompanyTaxId = "companyTaxID8",
    Currency = "currency0",
    DateOfBirth = DateTime.Parse("1960-12-30"),
    PersonalIdentification = new List<PersonalIdentification9>
    {
        new PersonalIdentification9
        {
            Id = "id8",
            Type = "type2",
            IssuedBy = new IssuedBy
            {
                AdministrativeArea = "administrativeArea4",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new PersonalIdentification9
        {
            Id = "id8",
            Type = "type2",
            IssuedBy = new IssuedBy
            {
                AdministrativeArea = "administrativeArea4",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

