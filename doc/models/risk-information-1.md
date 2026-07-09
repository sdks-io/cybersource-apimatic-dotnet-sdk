
# Risk Information 1

Contains the result of risk assessment.

*This model accepts additional fields of type object.*

## Structure

`RiskInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Profile` | [`Profile1`](../../doc/models/profile-1.md) | Optional | - |
| `Rules` | [`List<Rule>`](../../doc/models/rule.md) | Optional | - |
| `InfoCodes` | [`InfoCodes`](../../doc/models/info-codes.md) | Optional | - |
| `Velocity` | [`Velocity`](../../doc/models/velocity.md) | Optional | - |
| `CasePriority` | `int?` | Optional | You receive this field only if you subscribe to the Enhanced Case Management service. The priority level ranges from 1 (highest) to 5 (lowest); the default value is 3. If you do not assign a priority to your rules or to your profiles, the default value is given to the order.<br><br>For all possible values, see the `decision_case_priority` field description in the _Decision Manager Using the SCMP API Developer Guide_ on the [CyberSource Business Center.](https://ebc2.cybersource.com/ebc2/) Click **Decision Manager** > **Documentation** > **Guides** > _Decision Manager Using the SCMP API Developer Guide_ (PDF link). |
| `LocalTime` | `string` | Optional | The customer's local time (`hh:mm:ss`), which is calculated from the transaction request time and the<br>customer's billing address.<br><br>For details, see the `score_time_local` field description in the _Decision Manager Using the SCMP API Developer Guide_ on the [CyberSource Business Center.](https://ebc2.cybersource.com/ebc2/)<br><br>**Constraints**: *Maximum Length*: `255` |
| `Score` | [`Score`](../../doc/models/score.md) | Optional | - |
| `IpAddress` | [`IpAddress`](../../doc/models/ip-address.md) | Optional | Contains detailed response information about the customer's IP address. |
| `Providers` | `Dictionary<string, string>` | Optional | Name of the 3rd party provider, for example, Emailage.<br>For all possible values, see the `decision_provider_#_name` field description in the _Decision Manager Using the SCMP API Developer Guide_ on the [CyberSource Business Center.](https://ebc2.cybersource.com/ebc2/) Click **Decision Manager** > **Documentation** > **Guides** > _Decision Manager Using the SCMP API Developer Guide_ (PDF link). |
| `Travel` | [`Travel`](../../doc/models/travel.md) | Optional | - |
| `ProcessorResults` | [`ProcessorResults`](../../doc/models/processor-results.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

RiskInformation1 riskInformation1 = new RiskInformation1
{
    Profile = new Profile1
    {
        Name = "name0",
        DesinationQueue = "desinationQueue6",
        SelectorRule = "selectorRule8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Rules = new List<Rule>
    {
        new Rule
        {
            Name = "name8",
            Decision = "decision4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Rule
        {
            Name = "name8",
            Decision = "decision4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    InfoCodes = new InfoCodes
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
    },
    Velocity = new Velocity
    {
        Morphing = new List<Morphing>
        {
            new Morphing
            {
                Count = 234,
                FieldName = "fieldName4",
                InformationCode = "informationCode8",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            new Morphing
            {
                Count = 234,
                FieldName = "fieldName4",
                InformationCode = "informationCode8",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        Address = new List<string>
        {
            "address0",
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    CasePriority = 132,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

