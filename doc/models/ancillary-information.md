
# Ancillary Information

*This model accepts additional fields of type object.*

## Structure

`AncillaryInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TicketNumber` | `string` | Optional | Ticket number, which consists of the carrier code, form, and serial number, without the check digit.<br>**Important** This field is required in the U.S. in order for you to qualify for either the<br>custom payment service (CPS) or the electronic interchange reimbursement fee (EIRF) program.<br>Format: English characters only.<br>Optional field for ancillary services.<br><br>**Constraints**: *Maximum Length*: `15` |
| `PassengerName` | `string` | Optional | Name of the passenger. If the passenger’s name is not available, this value is the cardholder’s name. If neither the passenger’s name nor the cardholder’s name is available,<br>this value is a description of the ancillary purchase.<br>**Important** This field is required in the U.S. in order for you to qualify for either the custom payment service (CPS) or the electronic interchange reimbursement fee (EIRF)<br>program.<br>Format: English characters only.<br>Optional field for ancillary service.<br><br>**Constraints**: *Maximum Length*: `20` |
| `ConnectedTicketNumber` | `string` | Optional | Number for the airline ticket to which the ancillary purchase is connected.<br><br>If this purchase has a connection or relationship to another purchase such as a baggage fee for a passenger transport ticket, this field must contain the ticket number for the other purchase.<br><br>For a stand-alone purchase, the value for this field must be the same as the value for the `travelInformation.transit.airline.ancillaryInformation.ticketNumber` field.<br>**Important** This field is required in the U.S. in order for you to qualify for either the custom payment service (CPS) or the electronic interchange reimbursement fee (EIRF)<br>program.<br>Format: English characters only.<br>Optional request field for ancillary services.<br><br>**Constraints**: *Maximum Length*: `15` |
| `CreditReasonIndicator` | `string` | Optional | Reason for the credit.<br>Possible values:<br><br>- `A`: Cancellation of the ancillary passenger transport purchase.<br>- `B`: Cancellation of the airline ticket and the passenger transport ancillary purchase.<br>- `C`: Cancellation of the airline ticket.<br>- `O`: Other.<br>- `P`: Partial refund of the airline ticket.<br>  Format: English characters only.<br>  Optional field for ancillary services.<br><br>**Constraints**: *Maximum Length*: `15` |
| `Service` | [`List<Service>`](../../doc/models/service.md) | Optional | - |
| `FeeDescription` | `string` | Optional | This field contains the fee description for the airline ancillary service provided.<br>Format: Alphanumeric, 100 characters maximum.<br>Optional field for ancillary services.<br><br>**Constraints**: *Maximum Length*: `100` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

AncillaryInformation ancillaryInformation = new AncillaryInformation
{
    TicketNumber = "ticketNumber4",
    PassengerName = "passengerName0",
    ConnectedTicketNumber = "connectedTicketNumber6",
    CreditReasonIndicator = "creditReasonIndicator2",
    Service = new List<Service>
    {
        new Service
        {
            CategoryCode = "categoryCode0",
            SubCategoryCode = "subCategoryCode2",
            FeeAmount = "feeAmount6",
            FeeCode = "feeCode8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Service
        {
            CategoryCode = "categoryCode0",
            SubCategoryCode = "subCategoryCode2",
            FeeAmount = "feeAmount6",
            FeeCode = "feeCode8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Service
        {
            CategoryCode = "categoryCode0",
            SubCategoryCode = "subCategoryCode2",
            FeeAmount = "feeAmount6",
            FeeCode = "feeCode8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

