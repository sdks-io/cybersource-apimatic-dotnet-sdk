
# Passenger 3

*This model accepts additional fields of type object.*

## Structure

`Passenger3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FirstName` | `string` | Optional | First name of the passenger to whom the ticket was issued.<br>If there are multiple passengers, include all listed on the ticket.<br>Do not include special characters such as commas, hyphens, or apostrophes.<br>Only ASCII characters are supported.<br>Required for American Express SafeKey (U.S.) for travel-related requests.<br><br>**Constraints**: *Maximum Length*: `60` |
| `LastName` | `string` | Optional | Last name of the passenger to whom the ticket was issued.<br>If there are multiple passengers, include all listed on the ticket.<br>Do not include special characters such as commas, hyphens, or apostrophes.<br>Only ASCII characters are supported.<br>Required for American Express SafeKey (U.S.) for travel-related requests.<br><br>**Constraints**: *Maximum Length*: `60` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Passenger3 passenger3 = new Passenger3
{
    FirstName = "firstName2",
    LastName = "lastName6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

