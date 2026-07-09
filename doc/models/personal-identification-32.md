
# Personal Identification 32

*This model accepts additional fields of type object.*

## Structure

`PersonalIdentification32`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IssuingCountry` | `string` | Optional | Issuing country of the identification.  <br>The field format should be a 2 character ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^(\s{0,2}\|.{2})$` |
| `Id` | `string` | Optional | The ID number/value.<br><br>Visa Direct(35 characters)  <br>This tag will contain an acquirer-populated id value associated with the API.  <br>If `senderInformation.personalIdentification.type`=`BTHD`, then the id format must be `YYYYMMDD`.<br><br>**Constraints**: *Maximum Length*: `80` |
| `Type` | `string` | Optional | Visa Direct  <br>This tag will contain the type of sender identification.  <br>The valid values are:  <br>• `BTHD` (Date of birth)  <br>• `CUID` (Customer identification (unspecified))  <br>• `NTID` (National identification)  <br>• `PASN` (Passport number)  <br>• `DRLN` (Driver license)  <br>• `TXIN` (Tax identification)  <br>• `CPNY` (Company registration number)  <br>• `PRXY` (Proxy identification)  <br>• `SSNB` (Social security number)  <br>• `ARNB` (Alien registration number)  <br>• `LAWE` (Law enforcement identification)  <br>• `MILI` (Military identification)  <br>• `TRVL` (Travel identification (non-passport))  <br>• `EMAL` (Email)  <br>• `PHON` (Phone number)<br><br>**Constraints**: *Pattern*: `^(\s{0,4}\|.{4})$` |
| `PersonalIdType` | `string` | Optional | It denotes whether the tax ID is a business or individual tax ID.  <br>The valid values are:  <br>• `B` (Business)  <br>• `I` (Individual)<br><br>Visa Direct  <br>This field is required when `senderInformation.personalIdentification.type` has the value of `TXIN` (Tax identification).  <br>A value for `senderInformation.personalInformation.id` is required when `senderInformation.personalIdentification.personalIdType` is present in a request.<br><br>**Constraints**: *Pattern*: `^(\s{0,1}\|.{1})$` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PersonalIdentification32 personalIdentification32 = new PersonalIdentification32
{
    IssuingCountry = "issuingCountry6",
    Id = "id8",
    Type = "type8",
    PersonalIdType = "personalIdType8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

