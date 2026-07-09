
# Watchlistscreening

*This model accepts additional fields of type object.*

## Structure

`Watchlistscreening`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `string` | Optional | The status for the call can be:<br><br>- COMPLETED<br>- INVALID_REQUEST<br>- DECLINED |
| `Reason` | `string` | Optional | The reason of the status. Value can be<br><br>- `CUSTOMER_WATCHLIST_MATCH`<br>- `ADDRESS_COUNTRY_WATCHLIST_MATCH`<br>- `EMAIL_COUNTRY_WATCHLIST_MATCH`<br>- `IP_COUNTRY_WATCHLIST_MATCH`<br>- `INVALID_MERCHANT_CONFIGURATION` |
| `Message` | `string` | Optional | The message describing the reason of the status. Value can be<br><br>- The customer matched the Denied Parties List<br>- The Export bill_country/ship_country  match<br>- Export email_country match<br>- Export hostname_country/ip_country match |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Watchlistscreening watchlistscreening = new Watchlistscreening
{
    Status = "status2",
    Reason = "reason4",
    Message = "message0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

