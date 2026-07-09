
# Buyer Information 39

Contains information about the buyer.

*This model accepts additional fields of type object.*

## Structure

`BuyerInformation39`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PersonalIdentification` | [`List<PersonalIdentification>`](../../doc/models/personal-identification.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

BuyerInformation39 buyerInformation39 = new BuyerInformation39
{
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
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

