
# Transit

*This model accepts additional fields of type object.*

## Structure

`Transit`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Airline` | [`Airline`](../../doc/models/airline.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Transit transit = new Transit
{
    Airline = new Airline
    {
        IsDomestic = "isDomestic8",
        BookingReferenceNumber = "bookingReferenceNumber6",
        CarrierName = "carrierName0",
        TicketIssuer = new TicketIssuer
        {
            Code = "code2",
            Name = "name4",
            Address = "address0",
            Locality = "locality6",
            AdministrativeArea = "administrativeArea0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        TicketNumber = "ticketNumber4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

