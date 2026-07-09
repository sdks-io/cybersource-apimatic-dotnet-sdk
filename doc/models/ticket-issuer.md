
# Ticket Issuer

*This model accepts additional fields of type object.*

## Structure

`TicketIssuer`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Optional | IATA2 airline code.<br>Format: English characters only.<br>Required for Mastercard; optional for all other card types.<br><br>**Constraints**: *Maximum Length*: `4` |
| `Name` | `string` | Optional | Name of the ticket issuer. If you do not include this field,<br>CyberSource uses the value for your merchant name that is in the CyberSource merchant configuration database.<br><br>**Constraints**: *Maximum Length*: `20` |
| `Address` | `string` | Optional | Address of the company issuing the ticket.<br><br>**Constraints**: *Maximum Length*: `16` |
| `Locality` | `string` | Optional | City in which the transaction occurred.<br>If the name of the city exceeds 18 characters, use meaningful abbreviations.<br>Format: English characters only.<br>Optional request field.<br><br>**Constraints**: *Maximum Length*: `18` |
| `AdministrativeArea` | `string` | Optional | State in which transaction occured.<br><br>**Constraints**: *Maximum Length*: `18` |
| `PostalCode` | `string` | Optional | Zip code of the city in which transaction occured.<br><br>**Constraints**: *Maximum Length*: `15` |
| `Country` | `string` | Optional | Country in which transaction occured.<br><br>**Constraints**: *Maximum Length*: `18` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TicketIssuer ticketIssuer = new TicketIssuer
{
    Code = "code2",
    Name = "name4",
    Address = "address0",
    Locality = "locality6",
    AdministrativeArea = "administrativeArea0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

