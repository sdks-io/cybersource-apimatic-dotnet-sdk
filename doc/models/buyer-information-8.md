
# Buyer Information 8

*This model accepts additional fields of type object.*

## Structure

`BuyerInformation8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PersonalIdentification` | [`List<PersonalIdentification6>`](../../doc/models/personal-identification-6.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

BuyerInformation8 buyerInformation8 = new BuyerInformation8
{
    PersonalIdentification = new List<PersonalIdentification6>
    {
        new PersonalIdentification6
        {
            Type = "type2",
            Id = "id8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new PersonalIdentification6
        {
            Type = "type2",
            Id = "id8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new PersonalIdentification6
        {
            Type = "type2",
            Id = "id8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

