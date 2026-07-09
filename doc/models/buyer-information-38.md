
# Buyer Information 38

*This model accepts additional fields of type object.*

## Structure

`BuyerInformation38`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MerchantCustomerId` | `string` | Optional | Your identifier for the customer.<br><br>When a subscription or customer profile is being created, the maximum length for this field for most processors is 30. Otherwise, the maximum length is 100.<br><br>#### Comercio Latino<br><br>For recurring payments in Mexico, the value is the customer’s contract number.<br>Note Before you request the authorization, you must inform the issuer of the customer contract numbers that will be used for recurring transactions.<br><br>#### Worldpay VAP<br><br>For a follow-on credit with Worldpay VAP, CyberSource checks the following locations, in the order<br>given, for a customer account ID value and uses the first value it finds:<br><br>1. `customer_account_id` value in the follow-on credit request<br>2. Customer account ID value that was used for the capture that is being credited<br>3. Customer account ID value that was used for the original authorization<br>   If a customer account ID value cannot be found in any of these locations, then no value is used.<br><br>**Constraints**: *Maximum Length*: `100` |
| `PersonalIdentification` | [`List<PersonalIdentification>`](../../doc/models/personal-identification.md) | Optional | This array contains detailed information about the buyer's form of persoanl identification. |
| `MobilePhone` | `int` | Required | Cardholder’s mobile phone number.<br>**Important** Required for Visa Secure transactions in Brazil.<br>Do not use this request field for any other types of transactions. |
| `WorkPhone` | `int?` | Optional | Cardholder's work phone number. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

BuyerInformation38 buyerInformation38 = new BuyerInformation38
{
    MobilePhone = 254,
    MerchantCustomerId = "merchantCustomerId4",
    PersonalIdentification = new List<PersonalIdentification>
    {
        new PersonalIdentification
        {
            Type = "type2",
            Id = "id8",
            IssuedBy = "issuedBy6",
            VerificationResults = "verificationResults0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new PersonalIdentification
        {
            Type = "type2",
            Id = "id8",
            IssuedBy = "issuedBy6",
            VerificationResults = "verificationResults0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new PersonalIdentification
        {
            Type = "type2",
            Id = "id8",
            IssuedBy = "issuedBy6",
            VerificationResults = "verificationResults0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    WorkPhone = 60,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

