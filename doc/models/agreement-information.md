
# Agreement Information

*This model accepts additional fields of type object.*

## Structure

`AgreementInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AgreementId` | `string` | Optional | Identifier for the mandate being signed for. This mandate id is required for all the subsequent transactions. |
| `Id` | `string` | Optional | The processor specific billing agreement ID. References an approved recurring payment for goods or services. This value is sent by merchant via Cybersource to processor. The value sent in this field is procured by the merchant from the processor.<br><br>**Constraints**: *Maximum Length*: `128` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AgreementInformation agreementInformation = new AgreementInformation
{
    AgreementId = "agreementId4",
    Id = "id2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

