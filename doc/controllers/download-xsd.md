# Download XSD

```csharp
DownloadXsdController downloadXsdController = client.DownloadXsdController;
```

## Class Name

`DownloadXsdController`


# Get XSDV 2

Used to download XSDs for reports on no-auth.

```csharp
GetXsdv2Async(
    string reportDefinitionNameVersion)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reportDefinitionNameVersion` | `string` | Template, Required | Name and version of XSD file to download. Some XSDs only have one version. In that case version name is not needed. Some example values are DecisionManagerDetailReport, DecisionManagerTypes |

## Response Type

**200**: Ok

`Task`

## Example Usage

```csharp
string reportDefinitionNameVersion = "reportDefinitionNameVersion8";
try
{
    await downloadXsdController.GetXsdv2Async(reportDefinitionNameVersion);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad request. XSD file name may be invalid | `ApiException` |
| 404 | XSD file not found | `ApiException` |
| 500 | Internal Server Error | `ApiException` |

