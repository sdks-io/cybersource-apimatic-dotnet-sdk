
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(100)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| LogBuilder | [`LogBuilder`](../doc/log-builder.md) | Represents the logging configuration builder for API calls |

The API client can be initialized as follows:

## Code-Based Initialization

```csharp
using CyberSourceMergedSpec.Standard;
using Microsoft.Extensions.Logging;

namespace ConsoleApp;

CyberSourceMergedSpecClient client = new CyberSourceMergedSpecClient.Builder()
    .HttpClientConfig(httpClientConfig =>
        httpClientConfig.Timeout(TimeSpan.FromSeconds(100)))
    .LoggingConfig(config => config
        .LogLevel(LogLevel.Information)
        .RequestConfig(reqConfig => reqConfig.Body(true))
        .ResponseConfig(respConfig => respConfig.Headers(true))
    )
    .Build();
```

## Configuration-Based Initialization

```csharp
using CyberSourceMergedSpec.Standard;
using Microsoft.Extensions.Configuration;

namespace ConsoleApp;

// Build the IConfiguration using .NET conventions (JSON, environment, etc.)
var configuration = new ConfigurationBuilder()
    .AddJsonFile("config.json")
    .AddEnvironmentVariables() // [optional] read environment variables
    .Build();

// Instantiate your SDK and configure it from IConfiguration
var client = CyberSourceMergedSpecClient
    .FromConfiguration(configuration.GetSection("CyberSourceMergedSpec"));
```

See the [Configuration-Based Initialization](../doc/configuration-based-initialization.md) section for details.

## CyberSource Merged SpecClient Class

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

### Controllers

| Name | Description |
|  --- | --- |
| PaymentsController | Gets PaymentsController controller. |
| CaptureController | Gets CaptureController controller. |
| ReversalController | Gets ReversalController controller. |
| RefundController | Gets RefundController controller. |
| CreditController | Gets CreditController controller. |
| VoidController | Gets VoidController controller. |
| BillingAgreementsController | Gets BillingAgreementsController controller. |
| OrdersController | Gets OrdersController controller. |
| PaymentTokensController | Gets PaymentTokensController controller. |
| TransactionBatchesController | Gets TransactionBatchesController controller. |
| TokenizeController | Gets TokenizeController controller. |
| NetworkTokensController | Gets NetworkTokensController controller. |
| InstrumentIdentifierController | Gets InstrumentIdentifierController controller. |
| CustomerPaymentInstrumentController | Gets CustomerPaymentInstrumentController controller. |
| PaymentInstrumentController | Gets PaymentInstrumentController controller. |
| CustomerController | Gets CustomerController controller. |
| CustomerShippingAddressController | Gets CustomerShippingAddressController controller. |
| MicroformIntegrationController | Gets MicroformIntegrationController controller. |
| DecisionManagerController | Gets DecisionManagerController controller. |
| PullFundsController | Gets PullFundsController controller. |
| PayoutsController | Gets PayoutsController controller. |
| PlansController | Gets PlansController controller. |
| SubscriptionsController | Gets SubscriptionsController controller. |
| SubscriptionsFollowOnsController | Gets SubscriptionsFollowOnsController controller. |
| ReportsController | Gets ReportsController controller. |
| ReportDefinitionsController | Gets ReportDefinitionsController controller. |
| ReportDownloadsController | Gets ReportDownloadsController controller. |
| ReportSubscriptionsController | Gets ReportSubscriptionsController controller. |
| NetFundingsController | Gets NetFundingsController controller. |
| NotificationOfChangesController | Gets NotificationOfChangesController controller. |
| PurchaseAndRefundDetailsController | Gets PurchaseAndRefundDetailsController controller. |
| PaymentBatchSummariesController | Gets PaymentBatchSummariesController controller. |
| ConversionDetailsController | Gets ConversionDetailsController controller. |
| DownloadDtdController | Gets DownloadDtdController controller. |
| DownloadXsdController | Gets DownloadXsdController controller. |
| ChargebackSummariesController | Gets ChargebackSummariesController controller. |
| ChargebackDetailsController | Gets ChargebackDetailsController controller. |
| RetrievalSummariesController | Gets RetrievalSummariesController controller. |
| RetrievalDetailsController | Gets RetrievalDetailsController controller. |
| InterchangeClearingLevelDetailsController | Gets InterchangeClearingLevelDetailsController controller. |
| InvoicesController | Gets InvoicesController controller. |
| InvoiceSettingsController | Gets InvoiceSettingsController controller. |
| PayerAuthenticationController | Gets PayerAuthenticationController controller. |
| VerificationController | Gets VerificationController controller. |
| BinLookupController | Gets BinLookupController controller. |
| TransactionDetailsController | Gets TransactionDetailsController controller. |
| SearchTransactionsController | Gets SearchTransactionsController controller. |
| SecureFileShareController | Gets SecureFileShareController controller. |
| MerchantDefinedFieldsController | Gets MerchantDefinedFieldsController controller. |

### Properties

| Name | Description | Type |
|  --- | --- | --- |
| HttpClientConfiguration | Gets the configuration of the Http Client associated with this client. | [`IHttpClientConfiguration`](../doc/http-client-configuration.md) |
| Timeout | Http client timeout. | `TimeSpan` |
| Environment | Current API environment. | `Environment` |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `GetBaseUri(Server alias = Server.Default)` | Gets the URL for a particular alias in the current environment and appends it with template parameters. | `string` |
| `ToBuilder()` | Creates an object of the CyberSource Merged SpecClient using the values provided for the builder. | `Builder` |

## CyberSource Merged SpecClient Builder Class

Class to build instances of CyberSource Merged SpecClient.

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `HttpClientConfiguration(Action<`[`HttpClientConfiguration.Builder`](../doc/http-client-configuration-builder.md)`> action)` | Gets the configuration of the Http Client associated with this client. | `Builder` |
| `Timeout(TimeSpan timeout)` | Http client timeout. | `Builder` |
| `Environment(Environment environment)` | Current API environment. | `Builder` |

