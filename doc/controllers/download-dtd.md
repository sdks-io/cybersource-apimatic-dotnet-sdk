# Download DTD

```csharp
DownloadDtdController downloadDtdController = client.DownloadDtdController;
```

## Class Name

`DownloadDtdController`


# Get DTDV 2

Used to download DTDs for reports on no-auth.

```csharp
GetDtdv2Async(
    string reportDefinitionNameVersion)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reportDefinitionNameVersion` | `string` | Template, Required | Name and version of DTD file to download. Some DTDs only have one version. In that case version name is not needed. Some example values are ctdr-1.0, tdr, pbdr-1.1 |

## Response Type

**200**: Ok

`Task`

## Example Usage

```csharp
string reportDefinitionNameVersion = "reportDefinitionNameVersion8";
try
{
    await downloadDtdController.GetDtdv2Async(reportDefinitionNameVersion);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad request. DTD file name may be invalid | `ApiException` |
| 404 | DTD file not found | `ApiException` |
| 500 | Internal Server Error | `ApiException` |

