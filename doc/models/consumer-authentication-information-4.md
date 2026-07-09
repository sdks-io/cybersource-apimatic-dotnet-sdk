
# Consumer Authentication Information 4

*This model accepts additional fields of type object.*

## Structure

`ConsumerAuthenticationInformation4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `StrongAuthentication` | [`StrongAuthentication2`](../../doc/models/strong-authentication-2.md) | Optional | - |
| `AcsWindowSize` | `string` | Optional | An override field that a merchant can pass in to set the challenge window size to display to the end cardholder.  The ACS (Active Control Server) will reply with content that is formatted appropriately to this window size to allow for the best user experience.  The sizes are width x height in pixels of the window displayed in the cardholder browser window.<br><br>01 - 250x400<br><br>02 - 390x400<br><br>03 - 500x600<br><br>04 - 600x400<br><br>05 - Full page<br><br>**Constraints**: *Maximum Length*: `2` |
| `AlternateAuthenticationData` | `string` | Optional | Data that documents and supports a specific authentication process.<br><br>**Constraints**: *Maximum Length*: `2048` |
| `AlternateAuthenticationDate` | `string` | Optional | Date and time in UTC of the cardholder authentication. Format: YYYYMMDDHHMM<br><br>**Constraints**: *Maximum Length*: `14` |
| `AlternateAuthenticationMethod` | `string` | Optional | Mechanism used by the cardholder to authenticate to the 3D Secure requestor.<br>Possible values:<br><br>- `01`: No authentication occurred<br>- `02`: Login using merchant system credentials<br>- `03`: Login using Federated ID<br>- `04`: Login using issuer credentials<br>- `05`: Login using third-party authenticator<br>- `06`: Login using FIDO Authenticator |
| `AuthenticationDate` | `string` | Optional | The date/time of the authentication at the 3DS servers. RISK update authorization service in auth request<br>payload with value returned in `consumerAuthenticationInformation.alternateAuthenticationData` if merchant calls via CYBS or field can be<br>provided by merchant in authorization request if calling an external 3DS provider.<br><br>This field is supported for Cartes Bancaires Fast'R transactions on Credit Mutuel-CIC.<br>Format: YYYYMMDDHHMMSS<br><br>**Constraints**: *Maximum Length*: `14` |
| `AuthenticationTransactionId` | `string` | Optional | Payer authentication transaction identifier passed to link the check enrollment<br>and validate authentication messages.For Rupay,this is passed only in Re-Send OTP usecase.<br>**Note**: Required for Standard integration, Rupay Seamless server to server integration for enroll service.<br>Required for Hybrid integration for validate service.<br><br>**Constraints**: *Maximum Length*: `26` |
| `TransactionFlowIndicator` | `int?` | Optional | This  field is only applicable to Rupay and is optional. Merchant will have to pass a valid value from 01 through 07 which indicates the transaction flow. Below are the possible values.<br>01:NW- Transaction performed at domestic merchant.<br>02:TW- Transaction performed at domestic merchant along with Token provisioning.<br>03:IT- Transaction performed at International merchant.<br>04:AT- Authentication Transaction Only.<br>05:AW- Authentication transaction for provisioning.<br>06:DI- Domestic InApp Transaction.<br>07:II- International InApp transaction.<br>08:GC- Guest Checkout<br>09:ST- SI Authentication Transaction only<br>10:SW- SI Authorization along with token provisioning |
| `ChallengeCode` | `string` | Optional | Possible values:<br><br>- `01`: No preference<br>- `02`: No challenge request<br>- `03`: Challenge requested (3D Secure requestor preference)<br>- `04`: Challenge requested (mandate)<br>- `05`: No challenge requested (transactional risk analysis is already performed)<br>- `06`: No challenge requested (Data share only)<br>- `07`: No challenge requested (strong consumer authentication is already performed)<br>- `08`: No challenge requested (utilize whitelist exemption if no challenge required)<br>- `09`: Challenge requested (whitelist prompt requested if challenge required)<br>  **Note** This field will default to `01` on merchant configuration and can be overridden by the merchant.<br>  EMV 3D Secure version 2.1.0 supports values `01-04`. Version 2.2.0 supports values `01-09`. |
| `ChallengeStatus` | `string` | Optional | The `consumerAuthenticationInformation.challengeCode` indicates the authentication type/level, or challenge, that was presented to the cardholder<br>at checkout by the merchant when calling the Carte Bancaire 3DS servers via CYBS RISK services. It conveys to<br>the issuer the alternative authentication methods that the consumer used.<br><br>**Constraints**: *Maximum Length*: `2` |
| `CustomerCardAlias` | `string` | Optional | An alias that uniquely identifies the customer's account and credit card on file.<br>Note This field is required if Tokenization is enabled in the merchant profile settings.<br><br>**Constraints**: *Maximum Length*: `128` |
| `DecoupledAuthenticationIndicator` | `string` | Optional | Indicates whether the 3DS Requestor requests the ACS to utilize Decoupled Authentication and agrees to utilize Decoupled Authentication if the ACS confirms its use.<br><br>Possible Values:<br><br>Y - Decoupled Authentication is supported and preferred if challenge is necessary<br><br>N - Do not use Decoupled Authentication<br><br>**Default Value**: N<br><br>**Constraints**: *Maximum Length*: `1` |
| `DecoupledAuthenticationMaxTime` | `string` | Optional | Indicates the maximum amount of time that the 3DS Requestor will wait for an ACS (Active control server) to provide the results of a Decoupled Authentication transaction (in minutes).<br>Possible Values: Numeric values between 1 and 10080 accepted.<br><br>**Constraints**: *Maximum Length*: `5` |
| `DefaultCard` | `bool?` | Optional | Indicates that the card being used is the one designated as the primary payment card for purchase.<br>Recommended for Discover ProtectBuy. |
| `DeviceChannel` | `string` | Required | Determines the channel that the transaction came through. Possible Values: SDK/Browser/3RI. 3RI - 3DS request initiated.<br><br>**Constraints**: *Maximum Length*: `10` |
| `InstallmentTotalCount` | `int?` | Optional | An integer value greater than 1 indicating the max number of permitted authorizations for installment payments.<br>**Note** This is required if the merchant and cardholder have agreed to installment payments. |
| `MerchantFraudRate` | `string` | Optional | Calculated by merchants as per PSD2** RTS** (EEA** card fraud divided by all EEA card volumes).<br>Possible Values:<br>1 = Represents fraud rate <=1<br><br>2 = Represents fraud rate >1 and <=6<br><br>3 = Represents fraud rate >6 and <=13<br><br>4 = Represents fraud rate >13 and <=25<br><br>5 = Represents fraud rate >25<br><br>EEA** = European Economic Area<br>RTS** = Regulatory Technical Standards<br>PSD2** = Payment Services Directive<br><br>**Constraints**: *Maximum Length*: `2` |
| `MarketingOptIn` | `bool?` | Optional | Indicates whether the customer has opted in for marketing offers.<br>Recommended for Discover ProtectBuy. |
| `MarketingSource` | `string` | Optional | Indicates origin of the marketing offer. Recommended for Discover ProtectBuy.<br><br>**Constraints**: *Maximum Length*: `40` |
| `Mcc` | `string` | Optional | Merchant category code.<br>**Important** Required only for Visa Secure transactions in Brazil.<br>Do not use this request field for any other types of transactions.<br><br>**Constraints**: *Maximum Length*: `4` |
| `MerchantScore` | `int?` | Optional | Risk Score provided by merchants. This is specific for CB transactions. |
| `MessageCategory` | `string` | Optional | Category of the message for a specific use case. Possible values:<br><br>- `01`: PA- payment authentication<br>- `02`: NPA- non-payment authentication<br>- `03-79`: Reserved for EMVCo future use (values invalid until defined by EMVCo)<br>- `80-99`: Reserved for DS use |
| `NpaCode` | `string` | Optional | Non-Payer Authentication Indicator.<br>Possible values:<br><br>- `01`: Add card<br>- `02`: Maintain card information<br>- `03`: Cardholder verification for EMV token<br>- `04-80` Reserved for EMVCo<br>- `80-90` Reserved DS<br><br>**Constraints**: *Maximum Length*: `2` |
| `OverridePaymentMethod` | `string` | Optional | Specifies the Brazilian payment account type used for the transaction.<br>This field overrides other payment types that might be specified in the request.<br>Use one of the following values for this field:<br><br>- `NA`: Not applicable. Do not override other payment types that are specified in the request.<br>- `CR`: Credit card.<br>- `DB`: Debit card.<br>- `VSAVR`: Visa Vale Refeicao<br>- `VSAVA`: Visa Vale Alimentacao<br>  **Important** Required only for Visa Secure transactions in Brazil.<br>  Do not use this request field for any other types of transactions. |
| `OverrideCountryCode` | `string` | Optional | Two-character [ISO Standard Country Codes](https://developer.cybersource.com/library/documentation/sbc/quickref/countries_alpha_list.pdf)..<br><br>**Constraints**: *Maximum Length*: `2` |
| `PriorAuthenticationData` | `string` | Optional | This field carry data that the ACS can use to verify the authentication process.<br><br>**Constraints**: *Maximum Length*: `2048` |
| `PriorAuthenticationMethod` | `string` | Optional | Mechanism used by the Cardholder to previously authenticate to the 3DS Requestor.<br><br>01 - Frictionless authentication occurred by ACS<br><br>02 - Cardholder challenge occurred by ACS<br><br>03 - AVS verified<br><br>04 - Other issuer methods<br><br>05-79 - Reserved for EMVCo future use (values invalid until defined by EMVCo)<br><br>80-99 - Reserved for DS use<br><br>**Constraints**: *Maximum Length*: `2` |
| `PriorAuthenticationReferenceId` | `string` | Optional | This data element contains a ACS Transaction ID for a prior authenticated transaction.<br>For example, the first recurring transaction that was authenticated with the cardholder<br><br>**Constraints**: *Maximum Length*: `36` |
| `PriorAuthenticationTime` | `string` | Optional | Date and time in UTC of the prior cardholder authentication. Format – YYYYMMDDHHMM<br><br>**Constraints**: *Maximum Length*: `12` |
| `ProductCode` | `string` | Optional | Specifies the product code, which designates the type of transaction.<br>Specify one of the following values for this field:<br><br>- AIR: Airline purchase<br>  Important Required for American Express SafeKey (U.S.).<br>- `ACC`: Accommodation Rental<br>- `ACF`: Account funding<br>- `CHA`: Check acceptance<br>- `DIG`: Digital Goods<br>- `DSP`: Cash Dispensing<br>- `GAS`: Fuel<br>- `GEN`: General Retail<br>- `LUX`: Luxury Retail<br>- `PAL`: Prepaid activation and load<br>- `PHY`: Goods or services purchase<br>- `QCT`: Quasi-cash transaction<br>- `REN`: Car Rental<br>- `RES`: Restaurant<br>- `SVC`: Services<br>- `TBD`: Other<br>- `TRA`: Travel<br>  **Important** Required for Visa Secure transactions in Brazil.<br>  Do not use this request field for any other types of transactions.<br><br>**Constraints**: *Maximum Length*: `3` |
| `ReturnUrl` | `string` | Optional | The URL of the merchant’s return page. CyberSource adds this return URL to the step-up JWT and returns it in the<br>response of the Payer Authentication enrollment call. The merchant's return URL page serves as a listening URL.<br>Once the bank session completes, the merchant receives a POST to their URL. This response contains the completed<br>bank session’s transactionId. The merchant’s return page should capture the transaction ID and send it in the<br>Payer Authentication validation call.<br><br>**Constraints**: *Maximum Length*: `2048` |
| `RequestorId` | `string` | Optional | Cardinal's directory server assigned 3DS Requestor ID value<br><br>**Constraints**: *Maximum Length*: `35` |
| `RequestorInitiatedAuthenticationIndicator` | `string` | Optional | Indicates the type of 3RI request.<br><br>Possible Values:<br><br>01 - Recurring transaction<br><br>02 - Installment transaction<br><br>03 - Add card<br><br>04 - Maintain card<br><br>05 - Account verification<br><br>06 - Split/delayed shipment<br><br>07 - Top-up<br><br>08 - Mail Order<br><br>09 - Telephone Order<br><br>10 - Whitelist status check<br><br>11 - Other payment<br><br>**Constraints**: *Maximum Length*: `2` |
| `RequestorName` | `string` | Optional | Cardinal's directory server assigned 3DS Requestor Name value<br><br>**Constraints**: *Maximum Length*: `40` |
| `ReferenceId` | `string` | Optional | Reference ID that corresponds to the device fingerprinting data that was collected previously.<br>Note Required for Hybrid integration.<br><br>**Constraints**: *Maximum Length*: `50` |
| `SdkMaxTimeout` | `string` | Optional | This field indicates the maximum amount of time for all 3DS 2.0 messages to be communicated between all components (in minutes).<br><br>Possible Values:<br><br>Greater than or equal to 05 (05 is the minimum timeout to set)<br><br>Cardinal Default is set to 15<br><br>NOTE: This field is a required 3DS 2.0 field and Cardinal sends in a default of 15 if nothing is passed<br><br>**Constraints**: *Maximum Length*: `2` |
| `SecureCorporatePaymentIndicator` | `string` | Optional | Indicates dedicated payment processes and procedures were used, potential secure corporate payment exemption applies.<br>Possible Values : 0/1<br><br>**Constraints**: *Maximum Length*: `1` |
| `TransactionMode` | `string` | Optional | Transaction mode identifier. Identifies the channel from which the transaction originates.<br>Possible values:<br><br>- `M`: MOTO (Mail Order Telephone Order)<br>- `R`: Retail<br>- `S`: eCommerce<br>- `P`: Mobile Device<br>- `T`: Tablet |
| `WhiteListStatus` | `string` | Optional | Enables the communication of trusted beneficiary/whitelist status between the ACS, the DS and the 3DS Requestor.<br><br>Possible Values:<br><br>Y - 3DS Requestor is whitelisted by cardholder<br><br>N - 3DS Requestor is not whitelisted by cardholder<br><br>**Constraints**: *Maximum Length*: `1` |
| `ScoreRequest` | `int?` | Optional | Risk Assessment from Mastercard. This is to be sent by merchant if they would like to request a score |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ConsumerAuthenticationInformation4 consumerAuthenticationInformation4 = new ConsumerAuthenticationInformation4
{
    DeviceChannel = "deviceChannel2",
    StrongAuthentication = new StrongAuthentication2
    {
        AuthenticationIndicator = "authenticationIndicator4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    AcsWindowSize = "acsWindowSize2",
    AlternateAuthenticationData = "alternateAuthenticationData0",
    AlternateAuthenticationDate = "alternateAuthenticationDate8",
    AlternateAuthenticationMethod = "alternateAuthenticationMethod2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

