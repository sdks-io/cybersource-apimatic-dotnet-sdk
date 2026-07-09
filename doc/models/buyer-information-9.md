
# Buyer Information 9

*This model accepts additional fields of type object.*

## Structure

`BuyerInformation9`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DateOfBirth` | `string` | Optional | Recipient’s date of birth. **Format**: `YYYYMMDD`.<br><br>This field is a `pass-through`, which means that CyberSource ensures that the value is eight numeric characters<br>but otherwise does not verify the value or modify it in any way before sending it to the processor. If the field<br>is not required for the transaction, CyberSource does not forward it to the processor.<br><br>**Constraints**: *Maximum Length*: `8` |
| `Gender` | `string` | Optional | Customer's gender. Possible values are F (female), M (male),O (other).<br><br>**Constraints**: *Maximum Length*: `3` |
| `Language` | `string` | Optional | language setting of the user.<br>Supports 2-character language codes (e.g., en, fr) and 5-character locale values (e.g., en-US, fr-CA).<br><br>**Constraints**: *Maximum Length*: `5` |
| `NoteToSeller` | `string` | Optional | Note to the recipient of the funds in this transaction<br><br>**Constraints**: *Maximum Length*: `255` |
| `PersonalIdentification` | [`List<PersonalIdentification2>`](../../doc/models/personal-identification-2.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

BuyerInformation9 buyerInformation9 = new BuyerInformation9
{
    DateOfBirth = "dateOfBirth6",
    Gender = "gender4",
    Language = "language4",
    NoteToSeller = "noteToSeller6",
    PersonalIdentification = new List<PersonalIdentification2>
    {
        new PersonalIdentification2
        {
            Id = "id8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new PersonalIdentification2
        {
            Id = "id8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new PersonalIdentification2
        {
            Id = "id8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

