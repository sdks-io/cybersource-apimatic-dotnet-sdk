# Tokenize

An orchestration resource used to combine multiple API calls into a single request.

```csharp
TokenizeController tokenizeController = client.TokenizeController;
```

## Class Name

`TokenizeController`


# Tokenize

|  |  |  |  
| --- | --- | --- |
|The **Tokenize API** endpoint facilitates the creation of various TMS tokens such as Customers, Payment Instruments, Shipping Addresses, and Instrument Identifiers in a single operation. The request includes a processingInformation object, which specifies **"TOKEN_CREATE"** and the types of tokens to be created. The **tokenInformation** section of the request includes detailed information relevant to each token type. This includes attributes for Customers, Payment Instruments, Shipping Addresses, Instrument Identifiers and Transient Token data. The payload is flexible, allowing for different combinations of tokens to be created in a single request.|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|The **API response** includes a responses array, which details the outcome of the tokenization process for each requested resource type, such as Customer, Payment Instrument, Shipping Address, and Instrument Identifier. Each entry in this array provides an HTTP status code such as **201/200 for successful creations**, and a unique identifier for the newly created token.<br>In cases where token creation encounters issues, the response includes a **non-2XX** status code and an errors array for the affected resource. Each error object in the array details the **error type and a descriptive message** providing insight into why a particular token creation was not attempted or failed.

```csharp
TokenizeAsync(
    Models.PostTokenizeRequest postTokenizeRequest,
    string profileId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `postTokenizeRequest` | [`PostTokenizeRequest`](../../doc/models/post-tokenize-request.md) | Body, Required | - |
| `profileId` | `string` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |

## Response Type

**200**: Returns the responses from the orchestrated API requests.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TokenizeResponse](../../doc/models/tokenize-response.md).

## Example Usage

```csharp
PostTokenizeRequest postTokenizeRequest = new PostTokenizeRequest
{
};

try
{
    ApiResponse<TokenizeResponse> result = await tokenizeController.TokenizeAsync(postTokenizeRequest);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is TokenizeException)
    {
       // TODO: Handle TokenizeException exception here
    }
    if (e is TokenizeException2Exception)
    {
       // TODO: Handle TokenizeException2Exception exception here
    }
    if (e is TokenizeException3Exception)
    {
       // TODO: Handle TokenizeException3Exception exception here
    }
    if (e is TokenizeException4Exception)
    {
       // TODO: Handle TokenizeException4Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | [`TokenizeException`](../../doc/models/tokenize-exception.md) |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | [`TokenizeException2Exception`](../../doc/models/tokenize-exception-2-exception.md) |
| 424 | Failed Dependency: e.g. The profile represented by the profile-id may not exist or the profile-id was entered incorrectly. | [`TokenizeException3Exception`](../../doc/models/tokenize-exception-3-exception.md) |
| 500 | Unexpected error. | [`TokenizeException4Exception`](../../doc/models/tokenize-exception-4-exception.md) |

