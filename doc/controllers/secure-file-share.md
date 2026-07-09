# Secure File Share

```csharp
SecureFileShareController secureFileShareController = client.SecureFileShareController;
```

## Class Name

`SecureFileShareController`

## Methods

* [Get File Detail](../../doc/controllers/secure-file-share.md#get-file-detail)
* [Get File](../../doc/controllers/secure-file-share.md#get-file)


# Get File Detail

Get list of files and it's information of them available inside the report directory

```csharp
GetFileDetailAsync(
    DateTime startDate,
    DateTime endDate,
    string organizationId = null,
    string name = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `startDate` | `DateTime` | Query, Required | Valid start date in **ISO 8601 format**<br>Please refer the following link to know more about ISO 8601 format.[Rfc Date Format](https://xml2rfc.tools.ietf.org/public/rfc/html/rfc3339.html#anchor14)<br><br>**Example date format:**<br><br>- yyyy-MM-dd |
| `endDate` | `DateTime` | Query, Required | Valid end date in **ISO 8601 format**<br>Please refer the following link to know more about ISO 8601 format.[Rfc Date Format](https://xml2rfc.tools.ietf.org/public/rfc/html/rfc3339.html#anchor14)<br><br>**Example date format:**<br><br>- yyyy-MM-dd |
| `organizationId` | `string` | Query, Optional | Valid Cybersource Organization Id<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32`, *Pattern*: `[a-zA-Z0-9-_]+` |
| `name` | `string` | Query, Optional | **Tailored to searches for specific files with in given Date range**<br>example : MyTransactionDetailreport.xml<br><br>**Constraints**: *Pattern*: `[a-zA-Z0-9-_\.]+` |

## Response Type

**200**: Ok

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.V1FileDetailsGet200Response](../../doc/models/v1-file-details-get-200-response.md).

## Example Usage

```csharp
DateTime startDate = DateTime.Parse("2016-03-13");
DateTime endDate = DateTime.Parse("2016-03-13");
try
{
    ApiResponse<V1FileDetailsGet200Response> result = await secureFileShareController.GetFileDetailAsync(
        startDate,
        endDate
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is V1FilesGet400ResponseException)
    {
       // TODO: Handle V1FilesGet400ResponseException exception here
    }
    if (e is V1FileDetailsGet401ResponseException)
    {
       // TODO: Handle V1FileDetailsGet401ResponseException exception here
    }
    if (e is V1FileDetailsGet404ResponseException)
    {
       // TODO: Handle V1FileDetailsGet404ResponseException exception here
    }
    if (e is V1FileDetailsGet500ResponseException)
    {
       // TODO: Handle V1FileDetailsGet500ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request | [`V1FilesGet400ResponseException`](../../doc/models/v1-files-get-400-response-exception.md) |
| 401 | Ok | [`V1FileDetailsGet401ResponseException`](../../doc/models/v1-file-details-get-401-response-exception.md) |
| 404 | Files Info not found | [`V1FileDetailsGet404ResponseException`](../../doc/models/v1-file-details-get-404-response-exception.md) |
| 500 | Internal Server Error | [`V1FileDetailsGet500ResponseException`](../../doc/models/v1-file-details-get-500-response-exception.md) |


# Get File

Download a file for the given file identifier

```csharp
GetFileAsync(
    string fileId,
    string organizationId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fileId` | `string` | Template, Required | Unique identifier for each file |
| `organizationId` | `string` | Query, Optional | Valid Cybersource Organization Id<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32`, *Pattern*: `[a-zA-Z0-9-_]+` |

## Response Type

**200**: OK

`Task`

## Example Usage

```csharp
string fileId = "fileId6";
try
{
    await secureFileShareController.GetFileAsync(fileId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetFileException)
    {
       // TODO: Handle GetFileException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid Request | [`GetFileException`](../../doc/models/get-file-exception.md) |
| 404 | No Reports Found | `ApiException` |

