
# Getting Started with CyberSource Merged Spec

## Introduction

All CyberSource API specs merged together. These are available at https://developer.cybersource.com/api/reference/api-reference.html

## Install the Package

If you are building with .NET CLI tools then you can also use the following command:

```bash
dotnet add package CybersourceApimaticSDK --version 0.0.1
```

You can also view the package at:
https://www.nuget.org/packages/CybersourceApimaticSDK/0.0.1

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(100)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| LogBuilder | [`LogBuilder`](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/log-builder.md) | Represents the logging configuration builder for API calls |

The API client can be initialized as follows:

### Code-Based Initialization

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

### Configuration-Based Initialization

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

See the [Configuration-Based Initialization](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/configuration-based-initialization.md) section for details.

## List of APIs

* [Network Tokens](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/network-tokens.md)
* [Instrument Identifier](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/instrument-identifier.md)
* [Customer Payment Instrument](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/customer-payment-instrument.md)
* [Payment Instrument](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/payment-instrument.md)
* [Customer Shipping Address](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/customer-shipping-address.md)
* [Microform Integration](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/microform-integration.md)
* [Decision Manager](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/decision-manager.md)
* [Pull Funds](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/pull-funds.md)
* [Subscriptions Follow-Ons](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/subscriptions-follow-ons.md)
* [Report Definitions](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/report-definitions.md)
* [Report Downloads](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/report-downloads.md)
* [Report Subscriptions](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/report-subscriptions.md)
* [Net Fundings](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/net-fundings.md)
* [Notification of Changes](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/notification-of-changes.md)
* [Purchase and Refund Details](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/purchase-and-refund-details.md)
* [Payment Batch Summaries](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/payment-batch-summaries.md)
* [Conversion Details](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/conversion-details.md)
* [Download DTD](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/download-dtd.md)
* [Download XSD](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/download-xsd.md)
* [Chargeback Summaries](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/chargeback-summaries.md)
* [Chargeback Details](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/chargeback-details.md)
* [Retrieval Summaries](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/retrieval-summaries.md)
* [Retrieval Details](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/retrieval-details.md)
* [Interchange Clearing Level Details](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/interchange-clearing-level-details.md)
* [Invoice Settings](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/invoice-settings.md)
* [Payer Authentication](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/payer-authentication.md)
* [Bin Lookup](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/bin-lookup.md)
* [Merchant Defined Fields](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/merchant-defined-fields.md)
* [Payments](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/payments.md)
* [Capture](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/capture.md)
* [Reversal](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/reversal.md)
* [Refund](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/refund.md)
* [Credit](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/credit.md)
* [Void](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/void.md)
* [Billing Agreements](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/billing-agreements.md)
* [Orders](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/orders.md)
* [Payment-Tokens](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/payment-tokens.md)
* [Transaction Batches](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/transaction-batches.md)
* [Tokenize](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/tokenize.md)
* [Customer](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/customer.md)
* [Payouts](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/payouts.md)
* [Plans](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/plans.md)
* [Subscriptions](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/subscriptions.md)
* [Reports](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/reports.md)
* [Invoices](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/invoices.md)
* [Verification](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/verification.md)
* [Transaction Details](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/transaction-details.md)
* [Search Transactions](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/search-transactions.md)
* [Secure File Share](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/controllers/secure-file-share.md)

## SDK Infrastructure

### Configuration

* [Configuration-Based Initialization](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/configuration-based-initialization.md)
* [HttpClientConfiguration](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/http-client-configuration.md)
* [HttpClientConfigurationBuilder](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/http-client-configuration-builder.md)
* [LogBuilder](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/log-builder.md)
* [LogRequestBuilder](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/log-request-builder.md)
* [LogResponseBuilder](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/log-response-builder.md)
* [ProxyConfigurationBuilder](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/proxy-configuration-builder.md)

### HTTP

* [HttpCallback](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/http-callback.md)
* [HttpContext](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/http-context.md)
* [HttpRequest](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/http-request.md)
* [HttpResponse](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/api-exception.md)
* [ApiResponse](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/api-response.md)
* [ApiHelper](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/api-helper.md)
* [CustomDateTimeConverter](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/custom-date-time-converter.md)
* [UnixDateTimeConverter](https://www.github.com/sdks-io/cybersource-apimatic-dotnet-sdk/tree/0.0.1/doc/unix-date-time-converter.md)

