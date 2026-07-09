
# Weights

*This model accepts additional fields of type object.*

## Structure

`Weights`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Address` | `string` | Optional | Degree of correlation between a customer’s address and an entry in the DPL<br>before a match occurs. This field can contain one of the following values:<br><br>- exact: The address must be identical to the entry in the DPL.<br>- high: (default) The address cannot differ significantly from the entry in the DPL.<br>- medium: The address can differ slightly more from the entry in the DPL.<br>- low: The address can differ significantly from the entry in the DPL.<br><br>**Constraints**: *Maximum Length*: `6` |
| `Company` | `string` | Optional | Degree of correlation between a company address and an entry in the DPL<br>before a match occurs. This field can contain one of the following values:<br><br>- exact: The company name must be identical to the entry in the DPL.<br>- high: (default) The company name cannot differ significantly from the entry in the DPL.<br>- medium: The company name can differ slightly more from the entry in the DPL.<br>- low: The company name can differ significantly from the entry in the DPL.<br><br>**Constraints**: *Maximum Length*: `6` |
| `Name` | `string` | Optional | Degree of correlation between a customer’s name and an entry in the DPL<br>before a match occurs. This field can contain one of the following values:<br><br>- exact: The name must be identical to the entry in the DPL.<br>- high: (default) The name cannot differ significantly from the entry in the DPL.<br>- medium: The name can differ slightly more from the entry in the DPL.<br>- low: The name can differ significantly the entry in the DPL.<br><br>**Constraints**: *Maximum Length*: `6` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Weights weights = new Weights
{
    Address = "address2",
    Company = "company4",
    Name = "name6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

