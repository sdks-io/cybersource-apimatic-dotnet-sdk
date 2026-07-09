
# Client Reference Information 74

*This model accepts additional fields of type object.*

## Structure

`ClientReferenceInformation74`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Partner` | [`Partner16`](../../doc/models/partner-16.md) | Optional | - |
| `ApplicationName` | `string` | Optional | The name of the Connection Method client (such as Virtual Terminal or SOAP Toolkit API) that the merchant uses to send a transaction request to CyberSource. |
| `ApplicationVersion` | `string` | Optional | Version of the CyberSource application or integration used for a transaction. |
| `ApplicationUser` | `string` | Optional | The entity that is responsible for running the transaction and submitting the processing request to CyberSource. This could be a person, a system, or a connection method. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ClientReferenceInformation74 clientReferenceInformation74 = new ClientReferenceInformation74
{
    Partner = new Partner16
    {
        DeveloperId = "developerId0",
        SolutionId = "solutionId2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ApplicationName = "applicationName2",
    ApplicationVersion = "applicationVersion6",
    ApplicationUser = "applicationUser8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

