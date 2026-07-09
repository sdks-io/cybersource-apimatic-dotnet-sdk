
# Post Payment Credentials Request

*This model accepts additional fields of type object.*

## Structure

`PostPaymentCredentialsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentCredentialType` | `string` | Optional | The type of payment credentials to be returned.<br>By default, payment credentials include network token and cryptogram or dynamic CVV.<br>If "NETWORK_TOKEN" is supplied then only network token card number will be returned and no cryptogram or dynamic CVV will be requested.<br>If "SECURITY_CODE" is supplied then dynamic CVV will be requested and returned with the network token card number. Dynamic CVV is only supported for Amex and SCOF.<br>If "CRYPTOGRAM" is supplied then cryptogram will be requested and returned with the network token card number. Cryptogram is NOT supported for Amex.<br><br>Possible Values:<br><br>- NETWORK_TOKEN<br>- SECURITY_CODE<br>- CRYPTOGRAM |
| `TransactionType` | `string` | Optional | Specifies the type of transaction for which the network token credentials are required.<br>Possible Values:<br><br>- ECOM: Ecommerce transaction. If transactionType is not provided, ECOM is set as the default.<br>- AFT: Account Funding Transaction. This is only supported for VISA and paymentCredentialType of CRYPTOGRAM. |
| `ClientCorrelationId` | `string` | Optional | Used to correlate authentication and payment credential requests.<br><br>**Constraints**: *Maximum Length*: `36`, *Pattern*: `[A-Za-z0-9]+` |
| `OrderInformation` | [`OrderInformation33`](../../doc/models/order-information-33.md) | Optional | - |
| `MerchantInformation` | [`TmsMerchantInformation2`](../../doc/models/tms-merchant-information-2.md) | Optional | - |
| `DeviceInformation` | [`DeviceInformation11`](../../doc/models/device-information-11.md) | Optional | - |
| `AuthenticatedIdentities` | [`List<AuthenticatedIdentity1>`](../../doc/models/authenticated-identity-1.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PostPaymentCredentialsRequest postPaymentCredentialsRequest = new PostPaymentCredentialsRequest
{
    PaymentCredentialType = "CRYPTOGRAM",
    TransactionType = "ECOM",
    ClientCorrelationId = "ad30cf0c-b825-42ca-806c-bf06094b0b15",
    OrderInformation = new OrderInformation33
    {
        AmountDetails = new AmountDetails34
        {
            TotalAmount = "totalAmount4",
            Currency = "currency0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        BillTo = new BillTo20
        {
            FirstName = "firstName4",
            LastName = "lastName2",
            Address1 = "address16",
            Locality = "locality8",
            AdministrativeArea = "administrativeArea4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    MerchantInformation = new TmsMerchantInformation2
    {
        MerchantDescriptor = new MerchantDescriptor15
        {
            Name = "name2",
            Url = "url6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

