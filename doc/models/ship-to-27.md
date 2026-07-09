
# Ship to 27

*This model accepts additional fields of type object.*

## Structure

`ShipTo27`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Address1` | `string` | Optional | First line of the shipping address.<br><br>Required field for authorization if any shipping address information is included in the request; otherwise, optional.<br><br>#### Tax Calculation<br><br>Optional field for U.S. and Canadian taxes. Not applicable to international and value added taxes.<br>Billing address objects will be used to determine the cardholder’s location when shipTo objects are not present.<br><br>**Constraints**: *Maximum Length*: `60` |
| `Address2` | `string` | Optional | Second line of the shipping address.<br><br>Optional field.<br><br>#### Tax Calculation<br><br>Optional field for U.S. and Canadian taxes. Not applicable to international and value added taxes.<br>Billing address objects will be used to determine the cardholder’s location when shipTo objects are not present.<br><br>**Constraints**: *Maximum Length*: `60` |
| `Address3` | `string` | Optional | Third line of the shipping address.<br><br>#### Tax Calculation<br><br>Optional field for U.S. and Canadian taxes. Not applicable to international and value added taxes.<br>Billing address objects will be used to determine the cardholder’s location when shipTo objects are not present.<br><br>**Constraints**: *Maximum Length*: `60` |
| `AdministrativeArea` | `string` | Optional | State or province of the shipping address. Use the [State, Province, and Territory Codes for the United States and Canada](https://developer.cybersource.com/library/documentation/sbc/quickref/states_and_provinces.pdf) (maximum length: 2)<br><br>Required field for authorization if any shipping address information is included in the request and shipping to the U.S.<br>or Canada; otherwise, optional.<br><br>#### Tax Calculation<br><br>Optional field for U.S. and Canadian taxes. Not applicable to international and value added taxes.<br>Billing address objects will be used to determine the cardholder’s location when shipTo objects are not present.<br><br>**Constraints**: *Maximum Length*: `50` |
| `Country` | `string` | Optional | Country of the shipping address. Use the two-character [ISO Standard Country Codes.](http://apps.cybersource.com/library/documentation/sbc/quickref/countries_alpha_list.pdf)<br><br>Required field for authorization if any shipping address information is included in the request; otherwise, optional.<br><br>#### Tax Calculation<br><br>Optional field for U.S., Canadian, international tax, and value added taxes.<br>Billing address objects will be used to determine the cardholder’s location when shipTo objects are not present.<br><br>**Constraints**: *Maximum Length*: `3` |
| `DestinationTypes` | `string` | Optional | Shipping destination of item. Example: Commercial, Residential, Store<br><br>**Constraints**: *Maximum Length*: `25` |
| `Locality` | `string` | Optional | City of the shipping address.<br><br>Required field for authorization if any shipping address information is included in the request and shipping to the U.S. or<br>Canada; otherwise, optional.<br><br>#### Tax Calculation<br><br>Optional field for U.S. and Canadian taxes. Not applicable to international and value added taxes.<br>Billing address objects will be used to determine the cardholder’s location when shipTo objects are not present.<br><br>**Constraints**: *Maximum Length*: `50` |
| `FirstName` | `string` | Optional | First name of the recipient.<br><br>#### Litle<br><br>Maximum length: 25<br><br>#### All other processors<br><br>Maximum length: 60<br><br>Optional field.<br><br>**Constraints**: *Maximum Length*: `60` |
| `LastName` | `string` | Optional | Last name of the recipient.<br><br>#### Litle<br><br>Maximum length: 25<br><br>#### All other processors<br><br>Maximum length: 60<br><br>Optional field.<br><br>**Constraints**: *Maximum Length*: `60` |
| `MiddleName` | `string` | Optional | Middle name of the recipient.<br><br>#### Litle<br><br>Maximum length: 25<br><br>#### All other processors<br><br>Maximum length: 60<br><br>Optional field.<br><br>**Constraints**: *Maximum Length*: `60` |
| `PhoneNumber` | `string` | Optional | Phone number associated with the shipping address.<br><br>**Constraints**: *Maximum Length*: `15` |
| `PostalCode` | `string` | Optional | Postal code for the shipping address. The postal code must consist of 5 to 9 digits.<br><br>Required field for authorization if any shipping address information is included in the request and<br>shipping to the U.S. or Canada; otherwise, optional.<br><br>When the billing country is the U.S., the 9-digit postal code must follow this format:<br>[5 digits][dash][4 digits]<br><br>Example 12345-6789<br><br>When the billing country is Canada, the 6-digit postal code must follow this format:<br>[alpha][numeric][alpha][space][numeric][alpha][numeric]<br><br>Example A1B 2C3<br><br>#### American Express Direct<br><br>Before sending the postal code to the processor, all nonalphanumeric characters are removed and, if the<br>remaining value is longer than nine characters, the value is truncated starting from the right side.<br><br>#### Tax Calculation<br><br>Optional field for U.S. and Canadian taxes. Not applicable to international and value added taxes.<br>Billing address objects will be used to determine the cardholder’s location when shipTo objects are not present.<br><br>**Constraints**: *Maximum Length*: `32` |
| `DestinationCode` | `int?` | Optional | Indicates destination chosen for the transaction. Possible values:<br><br>- 01- Ship to cardholder billing address<br>- 02- Ship to another verified address on file with merchant<br>- 03- Ship to address that is different than billing address<br>- 04- Ship to store (store address should be populated on request)<br>- 05- Digital goods<br>- 06- Travel and event tickets, not shipped<br>- 07- Other |
| `Method` | `string` | Optional | Shipping method for the product. Possible values:<br><br>- lowcost: Lowest-cost service<br>- sameday: Courier or same-day service<br>- oneday: Next-day or overnight service<br>- twoday: Two-day service<br>- threeday: Three-day service<br>- pickup: Store pick-up<br>- other: Other shipping method<br>- none: No shipping method because product is a service or subscription<br>  Required for American Express SafeKey (U.S.).<br><br>**Constraints**: *Maximum Length*: `10` |
| `Email` | `string` | Optional | Email of the recipient.<br><br>**Constraints**: *Maximum Length*: `255` |
| `Company` | `string` | Optional | Name of the customer’s company.<br><br>**Constraints**: *Maximum Length*: `60` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ShipTo27 shipTo27 = new ShipTo27
{
    Address1 = "address18",
    Address2 = "address26",
    Address3 = "address34",
    AdministrativeArea = "administrativeArea0",
    Country = "country8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

