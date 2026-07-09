
# Ip Address

Contains detailed response information about the customer's IP address.

*This model accepts additional fields of type object.*

## Structure

`IpAddress`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AnonymizerStatus` | `string` | Optional | Indicates whether the transaction IP address is associated with a known anonymous proxy.<br><br>For all possible values, see the `score_ip_anonymizer_status` field description in the _Decision Manager Using the SCMP API Developer Guide_ on the [CyberSource Business Center.](https://ebc2.cybersource.com/ebc2/) Click **Decision Manager** > **Documentation** > **Guides** > _Decision Manager Using the SCMP API Developer Guide_ (PDF link).<br><br>**Constraints**: *Maximum Length*: `255` |
| `Locality` | `string` | Optional | Name of the city decoded from the IP address used directly or indirectly by the customer to send the order.<br><br>For all possible values, see the `score_ip_city` field description in the _Decision Manager Using the SCMP API Developer Guide_ on the [CyberSource Business Center.](https://ebc2.cybersource.com/ebc2/) Click **Decision Manager** > **Documentation** > **Guides** > _Decision Manager Using the SCMP API Developer Guide_ (PDF link).<br><br>**Constraints**: *Maximum Length*: `255` |
| `Country` | `string` | Optional | Name of the country decoded from the IP address used directly or indirectly by the customer to send the order.<br><br>For all possible values, see the `score_ip_country` field description in the _Decision Manager Using the SCMP API Developer Guide_ on the [CyberSource Business Center.](https://ebc2.cybersource.com/ebc2/) Click **Decision Manager** > **Documentation** > **Guides** > _Decision Manager Using the SCMP API Developer Guide_ (PDF link).<br><br>**Constraints**: *Maximum Length*: `255` |
| `AdministrativeArea` | `string` | Optional | Name of the state decoded from the IP address used directly or indirectly by the customer to send the order.<br><br>For all possible values, see the `score_ip_state` field description in the _Decision Manager Using the SCMP API Developer Guide_ on the [CyberSource Business Center.](https://ebc2.cybersource.com/ebc2/) Click **Decision Manager** > **Documentation** > **Guides** > _Decision Manager Using the SCMP API Developer Guide_ (PDF link).<br><br>**Constraints**: *Maximum Length*: `255` |
| `RoutingMethod` | `string` | Optional | Routing method decoded from the IP address used directly or indirectly by the customer to send the order.<br><br>For all possible values, see the `score_ip_routing_method` field description in the _Decision Manager Using the SCMP API Developer Guide_ on the [CyberSource Business Center.](https://ebc2.cybersource.com/ebc2/) Click **Decision Manager** > **Documentation** > **Guides** > _Decision Manager Using the SCMP API Developer Guide_ (PDF link).<br><br>**Constraints**: *Maximum Length*: `255` |
| `Carrier` | `string` | Optional | Provides the name of the organization that owns the ASN. The carrier is responsible for the traffic carried on the network or set of networks designated as an Autonomous System (AS) and identified by the ASN.<br>While there are more than 27,000 active ASNs, there are fewer carriers, because a single carrier often manages several ASNs.<br><br>**Constraints**: *Maximum Length*: `255` |
| `Organization` | `string` | Optional | The Registering Organization is the entity responsible for the actions and content associated with a given block of IP addresses. This is in contrast to the carrier, which is responsible for the routing of traffic for network blocks. Registering Organizations include many types of entities, including corporate, government, or educational entities, and ISPs managing the allocation and use of network blocks.<br><br>**Constraints**: *Maximum Length*: `255` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

IpAddress ipAddress = new IpAddress
{
    AnonymizerStatus = "anonymizerStatus0",
    Locality = "locality0",
    Country = "country4",
    AdministrativeArea = "administrativeArea6",
    RoutingMethod = "routingMethod0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

