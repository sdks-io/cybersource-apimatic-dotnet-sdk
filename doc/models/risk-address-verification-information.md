
# Risk Address Verification Information

*This model accepts additional fields of type object.*

## Structure

`RiskAddressVerificationInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AddressType` | `string` | Optional | Contains the record type of the postal code with which the address was matched.<br><br>#### U.S. Addresses<br><br>Depending on the quantity and quality of the address information provided,<br>this field contains one or two characters:<br><br>- One character: sufficient correct information was provided to result in accurate matching.<br>- Two characters: standardization would provide a better address if more or better<br>  input address information were available. The second character is D (default).<br><br>Blank fields are unassigned. When an address cannot be standardized, how the input<br>data was parsed determines the address type. In this case, standardization may indicate a street, rural route,<br>highway contract, general delivery, or PO box.<br><br>#### All Other Countries<br><br>This field contains one of the following values:<br><br>- P: Post.<br>- S: Street.<br>- x: Unknown.<br><br>**Constraints**: *Maximum Length*: `255` |
| `BarCode` | [`BarCode`](../../doc/models/bar-code.md) | Optional | - |
| `ApplicableRegion` | `string` | Optional | Value can be<br><br>- Canada<br>- US<br>- International<br>  The values of errorCode and statusCode mean different things depending on the applicable region.<br>  Refer to the guide for more info.<br><br>**Constraints**: *Maximum Length*: `255` |
| `ErrorCode` | `string` | Optional | Four-character error code returned for Canadian, US and international addresses.<br>For possible values, see Verification Services guide.<br>The meaning of the errorCode depends on value of applicableRegion.<br><br>**Constraints**: *Maximum Length*: `255` |
| `StatusCode` | `string` | Optional | Four-to-ten character status code returned for Canadian, US and international addresses.<br>For possible values, see Verification Services guide.<br>The meaning of the errorCode depends on value of applicableRegion.<br><br>**Constraints**: *Maximum Length*: `255` |
| `CareOf` | `string` | Optional | Care of data dropped from the standard address.<br><br>**Constraints**: *Maximum Length*: `255` |
| `MatchScore` | `int?` | Optional | Indicates the probable correctness of the address match. Returned for U.S. and Canadian addresses.<br>Returns a value from 0-9, where 0 is most likely to be correct and 9 is least<br>likely to be correct, or -1 if there is no address match. |
| `StandardAddress` | [`StandardAddress`](../../doc/models/standard-address.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

RiskAddressVerificationInformation riskAddressVerificationInformation = new RiskAddressVerificationInformation
{
    AddressType = "addressType0",
    BarCode = new BarCode
    {
        MValue = "value4",
        CheckDigit = 77.52,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ApplicableRegion = "applicableRegion0",
    ErrorCode = "errorCode2",
    StatusCode = "statusCode2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

