
# Client Reference Information 64

*This model accepts additional fields of type object.*

## Structure

`ClientReferenceInformation64`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Optional | Originator-generated order reference or tracking number. It is recommended that you send a unique value for each transaction so that you can perform meaningful searches for the transaction.<br><br>**Constraints**: *Maximum Length*: `50` |
| `ApplicationName` | `string` | Optional | The name of the Connection Method that the originator uses to send a transaction request to CyberSource.<br><br>**Constraints**: *Maximum Length*: `50` |
| `ApplicationVersion` | `string` | Optional | Version of the CyberSource application or integration used for a transaction.<br><br>**Constraints**: *Maximum Length*: `50` |
| `ApplicationUser` | `string` | Optional | The entity that is responsible for running the transaction and submitting the processing request to CyberSource. This could be a person, a system, or a connection method.<br><br>**Constraints**: *Maximum Length*: `60` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ClientReferenceInformation64 clientReferenceInformation64 = new ClientReferenceInformation64
{
    Code = "code0",
    ApplicationName = "applicationName4",
    ApplicationVersion = "applicationVersion2",
    ApplicationUser = "applicationUser4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

