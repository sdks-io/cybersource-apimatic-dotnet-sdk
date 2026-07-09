
# Personal Identification 31

*This model accepts additional fields of type object.*

## Structure

`PersonalIdentification31`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IssuingCountry` | `string` | Optional | Issuing country of the identification. The field format should be a 2 character ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Maximum Length*: `2` |
| `Id` | `string` | Optional | This tag will contain an acquirer-populated id value associated with the API.<br><br>**Constraints**: *Maximum Length*: `35` |
| `Type` | `string` | Optional | This tag will contain the type of recipient identification. The valid values are:<br><br>- `BTHD`: (Date of birth)<br>- `CUID`: (Customer identification (unspecified))<br>- `NTID`: (National identification)<br>- `PASN`: (Passport number)<br>- `DRLN`: (Driver license)<br>- `TXIN`: (Tax identification)<br>- `CPNY`: (Company registration number)<br>- `PRXY`: (Proxy identification)<br>- `SSNB`: (Social security number)<br>- `ARNB`: (Alien registration number)<br>- `LAWE`: (Law enforcement identification)<br>- `MILI`: (Military identification)<br>- `TRVL`: (Travel identification (non-passport))<br>- `EMAL`: (Email)<br>- `PHON`: (Phone number)<br><br>**Constraints**: *Pattern*: `^(\s{0,4}\|.{4})$` |
| `PersonalIdType` | `string` | Optional | This field denotes whether the Tax ID is a business or individual's Tax ID when idType contains the value of TXIN (Tax identification).<br>The valid values are: B (Business) I (Individual)<br><br>**Constraints**: *Pattern*: `^(\s{0,1}\|.{1})$` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PersonalIdentification31 personalIdentification31 = new PersonalIdentification31
{
    IssuingCountry = "issuingCountry6",
    Id = "id8",
    Type = "type2",
    PersonalIdType = "personalIdType8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

