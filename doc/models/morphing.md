
# Morphing

*This model accepts additional fields of type object.*

## Structure

`Morphing`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Count` | `int?` | Optional | Morphing count specified by the number #.<br><br>**Note** The count is not returned for the initial transaction. |
| `FieldName` | `string` | Optional | Field name of the morphing element. specified by the setting that you chose in the<br>Velocity Editor.<br><br>For all possible values, see the `decisionReply_morphingElement_#_fieldName` field description in the _Decision Manager Using the SCMP API Developer Guide_ on the [CyberSource Business Center.](https://ebc2.cybersource.com/ebc2/) Click **Decision Manager** > **Documentation** > **Guides** > _Decision Manager Using the SCMP API Developer Guide_ (PDF link).<br><br>**Constraints**: *Maximum Length*: `255` |
| `InformationCode` | `string` | Optional | Identifier that CyberSource assigned to the velocity rule specified by the number #.<br><br>For all possible values, see the `decision_velocity_morphing_#_info_code` field description in the _Decision Manager Using the SCMP API Developer Guide_ on the [CyberSource Business Center.](https://ebc2.cybersource.com/ebc2/) Click **Decision Manager** ><br><br>**Constraints**: *Maximum Length*: `255` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Morphing morphing = new Morphing
{
    Count = 234,
    FieldName = "fieldName4",
    InformationCode = "informationCode8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

