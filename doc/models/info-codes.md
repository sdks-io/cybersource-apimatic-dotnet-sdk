
# Info Codes

*This model accepts additional fields of type object.*

## Structure

`InfoCodes`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Velocity` | `List<string>` | Optional | List of information codes triggered by the order. These information codes were generated when you created<br>the order and product velocity rules and are returned so that you can associate them with the rules. |
| `Address` | `List<string>` | Optional | Indicates a mismatch between the customer’s billing and shipping addresses. |
| `CustomerList` | `List<string>` | Optional | Indicates that customer information is associated with transactions that are either on the negative or<br>the positive list. |
| `DeviceBehavior` | `List<string>` | Optional | Indicates the device behavior information code(s) returned from device fingerprinting. |
| `IdentityChange` | `List<string>` | Optional | Indicates excessive identity changes. The threshold is variable depending on the identity elements being<br>compared. |
| `Internet` | `List<string>` | Optional | Indicates a problem with the customer’s email address, IP address, or billing address. |
| `Phone` | `List<string>` | Optional | Indicates a problem with the customer’s phone number. |
| `Suspicious` | `List<string>` | Optional | Indicates that the customer provided potentially suspicious information. |
| `GlobalVelocity` | `List<string>` | Optional | Indicates that the customer has a high purchase frequency. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

InfoCodes infoCodes = new InfoCodes
{
    Velocity = new List<string>
    {
        "velocity8",
        "velocity9",
        "velocity0",
    },
    Address = new List<string>
    {
        "address8",
        "address9",
        "address0",
    },
    CustomerList = new List<string>
    {
        "customerList1",
    },
    DeviceBehavior = new List<string>
    {
        "deviceBehavior1",
    },
    IdentityChange = new List<string>
    {
        "identityChange2",
        "identityChange3",
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

