# Billing Agreements

A billingAgreement is a stand-alone transaction that is not linked to any previous transactions. It takes money from
your merchant bank account and returns it to the customer.

```csharp
BillingAgreementsController billingAgreementsController = client.BillingAgreementsController;
```

## Class Name

`BillingAgreementsController`

## Methods

* [Billing Agreements Registration](../../doc/controllers/billing-agreements.md#billing-agreements-registration)
* [Billing Agreements De Registration](../../doc/controllers/billing-agreements.md#billing-agreements-de-registration)
* [Billing Agreements Intimation](../../doc/controllers/billing-agreements.md#billing-agreements-intimation)


# Billing Agreements Registration

#### Standing Instruction:

Standing Instruction with or without Token. Transaction amount in case First payment is coming along with registration. Only 2 decimal places allowed

#### Create Mandate:

You can create a mandate through the direct debit mandate flow.
Possible create mandate status values:

- Pending—the create mandate request was successfully processed.
- Failed—the create mandate request was not accepted.

#### Import Mandate:

In the Bacs scheme, a mandate is created with a status of active. Direct debit collections can be made against it immediately.
You can import a mandate to the CyberSource database when:

- You have existing customers with signed, active mandates
- You manage mandates outside of CyberSource.

When you import an existing mandate to the CyberSource database, provide a unique value for the mandate ID or the request results in an error.
If an import mandate request is not accepted, the import mandate status value is failed.

```csharp
BillingAgreementsRegistrationAsync(
    Models.CreateBillingAgreement createBillingAgreement)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `createBillingAgreement` | [`CreateBillingAgreement`](../../doc/models/create-billing-agreement.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PtsV2CreateBillingAgreementPost201Response](../../doc/models/pts-v2-create-billing-agreement-post-201-response.md).

## Example Usage

```csharp
CreateBillingAgreement createBillingAgreement = new CreateBillingAgreement
{
};

try
{
    ApiResponse<PtsV2CreateBillingAgreementPost201Response> result = await billingAgreementsController.BillingAgreementsRegistrationAsync(createBillingAgreement);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PtsV2CreateBillingAgreementPost400ResponseException)
    {
       // TODO: Handle PtsV2CreateBillingAgreementPost400ResponseException exception here
    }
    if (e is PtsV2CreateBillingAgreementPost502ResponseException)
    {
       // TODO: Handle PtsV2CreateBillingAgreementPost502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2CreateBillingAgreementPost400ResponseException`](../../doc/models/pts-v2-create-billing-agreement-post-400-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2CreateBillingAgreementPost502ResponseException`](../../doc/models/pts-v2-create-billing-agreement-post-502-response-exception.md) |


# Billing Agreements De Registration

#### Standing Instruction:

Standing Instruction with or without Token.

#### Revoke Mandate:

When you revoke a mandate, any pending direct debits linked to that mandate are canceled. No notifications are sent.
When you revoke a mandate with no pending direct debits, the Bacs scheme or customer’s bank notify you of any subsequent direct debit events.
When you revoke a mandate, you cannot send a direct debit request using the mandate ID. Customer payments cannot be made against a revoked mandate.
You can revoke a mandate when the customer:

- Requests that you revoke the mandate.
- Closes their account with you.
  Possible revoke mandate status values -
- Revoked—the revoke mandate request was successfully processed.
- Failed—the revoke mandate request was not accepted.

#### Update Mandate:

In most cases, the account details of an existing mandate cannot be updated in the Bacs schema,
except by creating a new mandate. However, some very limited customer information, like name and address,
can be updated to the mandate without needing to revoke it first

#### Mandate Status:

After the customer signs the mandate, request that the mandate status service verify the mandate status.
Possible mandate status values:

- Active—the mandate is successfully created. A direct debit can be sent for this mandate ID.
- Pending—a pending mandate means the mandate is not yet signed.
- Failed—the customer did not authenticate.
- Expired—the deadline to create the mandate passed.
- Revoked—the mandate is cancelled.

#### Paypal Billing Agreement:

A billing agreement is set up between PayPal and your customer.
When you collect the details of a customer’s billing agreement, you are able to bill that customer without requiring an authorization for each payment.
You can bill the customer at the same time you process their PayPal Express checkout order, which simplifies your business processes.

```csharp
BillingAgreementsDeRegistrationAsync(
    Models.ModifyBillingAgreement modifyBillingAgreement,
    string id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `modifyBillingAgreement` | [`ModifyBillingAgreement`](../../doc/models/modify-billing-agreement.md) | Body, Required | - |
| `id` | `string` | Template, Required | ID for de-registration or cancellation of Billing Agreement |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PtsV2ModifyBillingAgreementPost201Response](../../doc/models/pts-v2-modify-billing-agreement-post-201-response.md).

## Example Usage

```csharp
ModifyBillingAgreement modifyBillingAgreement = new ModifyBillingAgreement
{
    AgreementInformation = new AgreementInformation8
    {
        Id = "G8UD2OKG49UW",
        ESignIndicator = "y",
    },
    ClientReferenceInformation = new ClientReferenceInformation28
    {
        Code = "TC84105-1",
    },
    AggregatorInformation = new AggregatorInformation5
    {
        Name = "aggregatorname",
        SubMerchant = new SubMerchant
        {
            Name = "rupay",
        },
    },
    ConsumerAuthenticationInformation = new ConsumerAuthenticationInformation2
    {
        AuthenticationTransactionContextId = "100000000000000000000000025253",
        TransactionToken = "AxjzbwSTcz9aHyOIL490/949UafAxfvksgAxHXa2/+xcVZ0CtA+AbkvF",
    },
    DeviceInformation = new DeviceInformation7
    {
        HttpAcceptBrowserValue = "http",
        IpAddress = "10.10.10.10",
        UserAgentBrowserValue = "safari",
    },
    InstallmentInformation = new InstallmentInformation4
    {
        Identifier = "1000000",
        PaymentType = "1",
    },
    MerchantInformation = new MerchantInformation12
    {
        CancelUrl = "https://www.valid.merchant.redirect.url.from.request.html?actioncancel",
        SuccessUrl = "https://www.valid.merchant.redirect.url.from.request.html?actionsuccess",
        FailureUrl = "https://www.valid.merchant.redirect.url.from.request.html?actionfailure",
    },
    OrderInformation = new OrderInformation20
    {
        AmountDetails = new AmountDetails23
        {
            TotalAmount = "100.00",
            Currency = "INR",
        },
        BillTo = new BillTo7
        {
            Address1 = "808 Metro Blvd",
            Address2 = "Suite A101",
            AdministrativeArea = "CA",
            Company = "Cybersource Trading Inc.",
            Country = "US",
            County = "San Francisco",
            District = "SF",
            Email = "srbuyeroffice@cybs.com",
            FirstName = "Comet",
            MiddleName = "Foster",
            LastName = "Bowditch",
            Locality = "San Francisco",
            PhoneNumber = "16501234567",
            PostalCode = "944041234",
            Title = "Senior Buyer",
        },
    },
    PaymentInformation = new PaymentInformation16
    {
        Card = new Card8
        {
            ExpirationMonth = "12",
            ExpirationYear = "2031",
            Number = "5082794233463",
            SecurityCode = "123",
            Type = "061",
        },
        PaymentType = new PaymentType13
        {
            Method = new Method13
            {
                Name = "SENTENIAL",
            },
            Name = "directDebitBacs",
        },
        Bank = new Bank7
        {
            Account = new Account9
            {
                Number = "1234567890ABCDEFGHIJ0123456789",
            },
            Iban = "NL51ABNC1122334455",
            SwiftCode = "ABNCNL2AGMK",
            Scheme = "bacs",
        },
    },
    ProcessingInformation = new ProcessingInformation20
    {
        CommerceIndicator = "rpy",
        ActionList = new List<string>
        {
            "UPDATE_AGREEMENT",
        },
    },
    BuyerInformation = new BuyerInformation7
    {
        DateOfBirth = "19990101",
        Gender = "F",
        Language = "en",
    },
};

string id = "id0";
try
{
    ApiResponse<PtsV2ModifyBillingAgreementPost201Response> result = await billingAgreementsController.BillingAgreementsDeRegistrationAsync(
        modifyBillingAgreement,
        id
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PtsV2ModifyBillingAgreementPost400ResponseException)
    {
       // TODO: Handle PtsV2ModifyBillingAgreementPost400ResponseException exception here
    }
    if (e is PtsV2ModifyBillingAgreementPost502ResponseException)
    {
       // TODO: Handle PtsV2ModifyBillingAgreementPost502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2ModifyBillingAgreementPost400ResponseException`](../../doc/models/pts-v2-modify-billing-agreement-post-400-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2ModifyBillingAgreementPost502ResponseException`](../../doc/models/pts-v2-modify-billing-agreement-post-502-response-exception.md) |


# Billing Agreements Intimation

Standing Instruction with or without Token.

```csharp
BillingAgreementsIntimationAsync(
    Models.IntimateBillingAgreement intimateBillingAgreement,
    string id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `intimateBillingAgreement` | [`IntimateBillingAgreement`](../../doc/models/intimate-billing-agreement.md) | Body, Required | - |
| `id` | `string` | Template, Required | ID for intimation of Billing Agreement |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PtsV2CreditsPost201Response1](../../doc/models/pts-v2-credits-post-201-response-1.md).

## Example Usage

```csharp
IntimateBillingAgreement intimateBillingAgreement = new IntimateBillingAgreement
{
    InstallmentInformation = new InstallmentInformation4
    {
        AlertPreference = "SMS",
        FirstInstallmentDate = "2111",
        Identifier = "1000000000",
        LastInstallmentDate = "3110",
        MaxAmount = "1000",
        MinAmount = "100",
        PaymentType = "1",
        PreferredDay = "1",
        Sequence = 2,
    },
    MerchantInformation = new MerchantInformation12
    {
        TransactionLocalDateTime = "20211216124549",
    },
    OrderInformation = new OrderInformation20
    {
        AmountDetails = new AmountDetails23
        {
            TotalAmount = "00",
            Currency = "INR",
        },
    },
    PaymentInformation = new PaymentInformation16
    {
        Card = new Card8
        {
            ExpirationMonth = "12",
            ExpirationYear = "2031",
            Number = "5082302886091",
            SecurityCode = "123",
            Type = "061",
        },
    },
};

string id = "id0";
try
{
    ApiResponse<PtsV2CreditsPost201Response1> result = await billingAgreementsController.BillingAgreementsIntimationAsync(
        intimateBillingAgreement,
        id
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PtsV2CreditsPost400Response2Exception)
    {
       // TODO: Handle PtsV2CreditsPost400Response2Exception exception here
    }
    if (e is PtsV2CreditsPost502Response2Exception)
    {
       // TODO: Handle PtsV2CreditsPost502Response2Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2CreditsPost400Response2Exception`](../../doc/models/pts-v2-credits-post-400-response-2-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2CreditsPost502Response2Exception`](../../doc/models/pts-v2-credits-post-502-response-2-exception.md) |

