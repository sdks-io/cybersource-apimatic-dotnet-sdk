
# Ancillary Information 2

*This model accepts additional fields of type object.*

## Structure

`AncillaryInformation2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TicketNumber` | `string` | Optional | Ticket number, which consists of the carrier code, form, and serial number, without the check digit.<br>**Important** This field is required in the U.S. in order for you to qualify for either the<br>custom payment service (CPS) or the electronic interchange reimbursement fee (EIRF) program.<br>Format: English characters only.<br>Optional field for ancillary services.<br><br>**Constraints**: *Maximum Length*: `15` |
| `PassengerName` | `string` | Optional | Name of the passenger. If the passenger’s name is not available, this value is the cardholder’s name. If neither the passenger’s name nor the cardholder’s name is available,<br>this value is a description of the ancillary purchase.<br>**Important** This field is required in the U.S. in order for you to qualify for either the custom payment service (CPS) or the electronic interchange reimbursement fee (EIRF)<br>program.<br>Format: English characters only.<br>Optional field for ancillary service.<br><br>**Constraints**: *Maximum Length*: `20` |
| `ConnectedTicketNumber` | `string` | Optional | Number for the airline ticket to which the ancillary purchase is connected.<br><br>If this purchase has a connection or relationship to another purchase such as a baggage fee for a passenger transport ticket, this field must contain the ticket number for the other purchase.<br><br>For a stand-alone purchase, the value for this field must be the same as the value for the `travelInformation.transit.airline.ancillaryInformation.ticketNumber` field.<br>**Important** This field is required in the U.S. in order for you to qualify for either the custom payment service (CPS) or the electronic interchange reimbursement fee (EIRF)<br>program.<br>Format: English characters only.<br>Optional request field for ancillary services.<br><br>**Constraints**: *Maximum Length*: `15` |
| `CreditReasonIndicator` | `string` | Optional | Reason for the credit.<br>Possible values:<br><br>- `A`: Cancellation of the ancillary passenger transport purchase.<br>- `B`: Cancellation of the airline ticket and the passenger transport ancillary purchase.<br>- `C`: Cancellation of the airline ticket.<br>- `O`: Other.<br>- `P`: Partial refund of the airline ticket.<br>  Format: English characters only.<br>  Optional field for ancillary services.<br><br>**Constraints**: *Maximum Length*: `15` |
| `Service` | [`List<Service2>`](../../doc/models/service-2.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

AncillaryInformation2 ancillaryInformation2 = new AncillaryInformation2
{
    TicketNumber = "ticketNumber6",
    PassengerName = "passengerName8",
    ConnectedTicketNumber = "connectedTicketNumber6",
    CreditReasonIndicator = "creditReasonIndicator4",
    Service = new List<Service2>
    {
        new Service2
        {
            CategoryCode = "categoryCode0",
            SubCategoryCode = "subCategoryCode2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Service2
        {
            CategoryCode = "categoryCode0",
            SubCategoryCode = "subCategoryCode2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

