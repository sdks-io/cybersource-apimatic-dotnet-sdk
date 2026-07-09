
# Ivr

*This model accepts additional fields of type object.*

## Structure

`Ivr`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EnabledMessage` | `bool?` | Optional | Flag to indicate if a valid IVR transaction was detected. |
| `EncryptionKey` | `string` | Optional | Encryption key to be used in the event the ACS requires encryption of the credential field.<br><br>**Constraints**: *Maximum Length*: `16` |
| `EncryptionMandatory` | `bool?` | Optional | Flag to indicate if the ACS requires the credential to be encrypted. |
| `EncryptionType` | `string` | Optional | An indicator from the ACS to inform the type of encryption that should be used in the event the ACS requires encryption of the credential field.<br><br>**Constraints**: *Maximum Length*: `20` |
| `Label` | `string` | Optional | An ACS Provided label that can be presented to the Consumer. Recommended use with an application.<br><br>**Constraints**: *Maximum Length*: `20` |
| `Prompt` | `string` | Optional | An ACS provided string that can be presented to the Consumer. Recommended use with an application.<br><br>**Constraints**: *Maximum Length*: `80` |
| `StatusMessage` | `string` | Optional | An ACS provided message that can provide additional information or details.<br><br>**Constraints**: *Maximum Length*: `80` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Ivr ivr = new Ivr
{
    EnabledMessage = false,
    EncryptionKey = "encryptionKey4",
    EncryptionMandatory = false,
    EncryptionType = "encryptionType2",
    Label = "label8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

