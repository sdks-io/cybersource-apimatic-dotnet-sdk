
# Tss V2 Transactions Post 201 Response

*This model accepts additional fields of type object.*

## Structure

`TssV2TransactionsPost201Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SearchId` | `string` | Optional | An unique identification number assigned by CyberSource to identify each Search request.<br><br>**Constraints**: *Maximum Length*: `60` |
| `Save` | `bool?` | Optional | Indicates whether or not you want to save this search request for future use. The options are:<br><br>* `true`<br>* `false` (default value)<br><br>If set to `true`, this field returns<br>`searchID` in the response. You can use this value to retrieve the details of the saved search. |
| `Name` | `string` | Optional | Name of this search. When `save` is set to `true`, this search is saved with this name. |
| `Timezone` | `string` | Optional | Merchant’s time zone in ISO standard, using the TZ database format. For example: `America/Chicago` |
| `Query` | `string` | Optional | String that contains the filters and variables for which you want to search. For information about supported field-filters and operators, see the [Query Filters](https://developer.cybersource.com/api/developer-guides/dita-txn-search-details-rest-api-dev-guide-102718/txn-search-intro/txn-filtering.html) section of the Transaction Search Developer Guide. |
| `Offset` | `int?` | Optional | Controls the starting point within the collection of results, which defaults to 0. The first item in the collection is retrieved by setting a zero offset.<br><br>For example, if you have a collection of 15 items to be retrieved from a resource and you specify limit=5, you can retrieve the entire set of results in 3 successive requests by varying the offset value like this:<br><br>`offset=0`<br>`offset=5`<br>`offset=10`<br><br>**Note:** If an offset larger than the number of results is provided, this will result in no embedded object being returned. |
| `Limit` | `int?` | Optional | Controls the maximum number of items that may be returned for a single request. The default is 20, the maximum is 2500. |
| `Sort` | `string` | Optional | A comma separated list of the following form:<br><br>`submitTimeUtc:desc` |
| `Count` | `int?` | Optional | Results for this page, this could be below the limit. |
| `TotalCount` | `int?` | Optional | Total number of results. |
| `SubmitTimeUtc` | `string` | Optional | Time of request in UTC. Format: `YYYY-MM-DDThh:mm:ssZ`<br>**Example** `2016-08-11T22:47:57Z` equals August 11, 2016, at 22:47:57 (10:47:57 p.m.).<br>The `T` separates the date and the time. The `Z` indicates UTC.<br><br>Returned by Cybersource for all services. |
| `Embedded` | [`Embedded56`](../../doc/models/embedded-56.md) | Optional | - |
| `Links` | [`Links1`](../../doc/models/links-1.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TssV2TransactionsPost201Response tssV2TransactionsPost201Response = new TssV2TransactionsPost201Response
{
    SearchId = "searchId2",
    Save = false,
    Name = "name8",
    Timezone = "timezone8",
    Query = "query8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

