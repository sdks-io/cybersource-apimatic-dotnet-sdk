
# Create Search Request

*This model accepts additional fields of type object.*

## Structure

`CreateSearchRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Save` | `bool?` | Optional | Indicates whether or not you want to save this search request for future use. The options are:<br><br>* `true`<br>* `false` (default value)<br><br>If set to `true`, this field returns<br>`searchID` in the response. You can use this value to retrieve the details of the saved search. |
| `Name` | `string` | Optional | Name of this search. When `save` is set to `true`, this search is saved with this name. |
| `Timezone` | `string` | Optional | Merchant’s time zone in ISO standard, using the TZ database format. For example: `America/Chicago` |
| `Query` | `string` | Optional | String that contains the filters and variables for which you want to search. For information about supported field-filters and operators, see the [Query Filters](https://developer.cybersource.com/api/developer-guides/dita-txn-search-details-rest-api-dev-guide-102718/txn-search-intro/txn-filtering.html) section of the Transaction Search Developer Guide. |
| `Offset` | `int?` | Optional | Controls the starting point within the collection of results, which defaults to 0. The first item in the collection is retrieved by setting a zero offset.<br><br>For example, if you have a collection of 15 items to be retrieved from a resource and you specify limit=5, you can retrieve the entire set of results in 3 successive requests by varying the offset value like this:<br><br>`offset=0`<br>`offset=5`<br>`offset=10`<br><br>**Note:** If an offset larger than the number of results is provided, this will result in no embedded object being returned. |
| `Limit` | `int?` | Optional | Controls the maximum number of items that may be returned for a single request. The default is 20, the maximum is 2500. |
| `Sort` | `string` | Optional | A comma separated list of the following form:<br><br>`submitTimeUtc:desc` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

CreateSearchRequest createSearchRequest = new CreateSearchRequest
{
    Save = false,
    Name = "Search By Code",
    Timezone = "America/Chicago",
    Query = "clientReferenceInformation.code:123456 AND submitTimeUtc:[NOW/DAY-7DAYS TO NOW/DAY+1DAY}",
    Offset = 0,
    Limit = 100,
    Sort = "id:asc, submitTimeUtc:asc",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

