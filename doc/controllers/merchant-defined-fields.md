# Merchant Defined Fields

```csharp
MerchantDefinedFieldsController merchantDefinedFieldsController = client.MerchantDefinedFieldsController;
```

## Class Name

`MerchantDefinedFieldsController`

## Methods

* [Get Merchant Defined Fields Definitions](../../doc/controllers/merchant-defined-fields.md#get-merchant-defined-fields-definitions)
* [Create Merchant Defined Field Definition](../../doc/controllers/merchant-defined-fields.md#create-merchant-defined-field-definition)
* [Put Merchant Defined Fields Definitions](../../doc/controllers/merchant-defined-fields.md#put-merchant-defined-fields-definitions)
* [Delete Merchant Defined Fields Definitions](../../doc/controllers/merchant-defined-fields.md#delete-merchant-defined-fields-definitions)


# Get Merchant Defined Fields Definitions

Get all merchant defined fields for a given reference type

```csharp
GetMerchantDefinedFieldsDefinitionsAsync(
    Models.ReferenceType referenceType)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `referenceType` | [`ReferenceType`](../../doc/models/reference-type.md) | Template, Required | The reference type for which merchant defined fields are to be fetched. Available values are Invoice, Purchase, Donation |

## Response Type

**200**: Get all merchant defined fields for a given reference type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [List<Models.GetMerchantDefinedFieldsDefinitionsResponse>](../../doc/models/get-merchant-defined-fields-definitions-response.md).

## Example Usage

```csharp
ReferenceType referenceType = ReferenceType.Donation;
try
{
    ApiResponse<List<GetMerchantDefinedFieldsDefinitionsResponse>> result = await merchantDefinedFieldsController.GetMerchantDefinedFieldsDefinitionsAsync(referenceType);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetMerchantDefinedFieldsDefinitionsException)
    {
       // TODO: Handle GetMerchantDefinedFieldsDefinitionsException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Merchant defined fields not found | [`GetMerchantDefinedFieldsDefinitionsException`](../../doc/models/get-merchant-defined-fields-definitions-exception.md) |


# Create Merchant Defined Field Definition

Create merchant defined field for a given reference type

```csharp
CreateMerchantDefinedFieldDefinitionAsync(
    Models.ReferenceType referenceType,
    Models.MerchantDefinedFieldDefinitionRequest merchantDefinedFieldDefinitionRequest)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `referenceType` | [`ReferenceType`](../../doc/models/reference-type.md) | Template, Required | The reference type for which merchant defined fields are to be fetched. Available values are Invoice, Purchase, Donation |
| `merchantDefinedFieldDefinitionRequest` | [`MerchantDefinedFieldDefinitionRequest`](../../doc/models/merchant-defined-field-definition-request.md) | Body, Required | - |

## Response Type

**201**: Create merchant defined field for a given reference type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [List<Models.CreateMerchantDefinedFieldDefinitionResponse>](../../doc/models/create-merchant-defined-field-definition-response.md).

## Example Usage

```csharp
ReferenceType referenceType = ReferenceType.Donation;
MerchantDefinedFieldDefinitionRequest merchantDefinedFieldDefinitionRequest = new MerchantDefinedFieldDefinitionRequest
{
    FieldType = FieldType.Text,
    Label = "label4",
    MerchantDefinedDataIndex = 204,
    CustomerVisible = false,
    TextMinLength = 0,
    TextMaxLength = 100,
    ReadOnly = false,
};

try
{
    ApiResponse<List<CreateMerchantDefinedFieldDefinitionResponse>> result = await merchantDefinedFieldsController.CreateMerchantDefinedFieldDefinitionAsync(
        referenceType,
        merchantDefinedFieldDefinitionRequest
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateMerchantDefinedFieldDefinitionException)
    {
       // TODO: Handle CreateMerchantDefinedFieldDefinitionException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | MerchantDefinedData definition is already updated or Merchant Defined Data Index is already assigned | [`CreateMerchantDefinedFieldDefinitionException`](../../doc/models/create-merchant-defined-field-definition-exception.md) |
| 409 | MerchantDefinedData definition is already updated or Merchant Defined Data Index is already assigned | [`CreateMerchantDefinedFieldDefinitionException`](../../doc/models/create-merchant-defined-field-definition-exception.md) |
| 412 | Merchant has exceeded limit for type {referenceType} | [`CreateMerchantDefinedFieldDefinitionException`](../../doc/models/create-merchant-defined-field-definition-exception.md) |


# Put Merchant Defined Fields Definitions

Update a MerchantDefinedField by ID

```csharp
PutMerchantDefinedFieldsDefinitionsAsync(
    Models.ReferenceType referenceType,
    long id,
    Models.MerchantDefinedFieldCore merchantDefinedFieldCore)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `referenceType` | [`ReferenceType`](../../doc/models/reference-type.md) | Template, Required | - |
| `id` | `long` | Template, Required | - |
| `merchantDefinedFieldCore` | [`MerchantDefinedFieldCore`](../../doc/models/merchant-defined-field-core.md) | Body, Required | - |

## Response Type

**200**: A list of MerchantDefinedField

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [List<Models.PutMerchantDefinedFieldsDefinitionsResponse>](../../doc/models/put-merchant-defined-fields-definitions-response.md).

## Example Usage

```csharp
ReferenceType referenceType = ReferenceType.Donation;
long id = 112L;
MerchantDefinedFieldCore merchantDefinedFieldCore = new MerchantDefinedFieldCore
{
    FieldType = FieldType.Text,
    Label = "label6",
    MerchantDefinedDataIndex = 212,
    CustomerVisible = false,
    TextMinLength = 0,
    TextMaxLength = 100,
    ReadOnly = false,
};

try
{
    ApiResponse<List<PutMerchantDefinedFieldsDefinitionsResponse>> result = await merchantDefinedFieldsController.PutMerchantDefinedFieldsDefinitionsAsync(
        referenceType,
        id,
        merchantDefinedFieldCore
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PutMerchantDefinedFieldsDefinitionsException)
    {
       // TODO: Handle PutMerchantDefinedFieldsDefinitionsException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Wrong referenceType in the path | [`PutMerchantDefinedFieldsDefinitionsException`](../../doc/models/put-merchant-defined-fields-definitions-exception.md) |
| 409 | MerchantDefinedData definition is already updated or Merchant Defined Data Index is already assigned | [`PutMerchantDefinedFieldsDefinitionsException`](../../doc/models/put-merchant-defined-fields-definitions-exception.md) |


# Delete Merchant Defined Fields Definitions

Delete a MerchantDefinedField by ID

```csharp
DeleteMerchantDefinedFieldsDefinitionsAsync(
    Models.ReferenceType referenceType,
    long id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `referenceType` | [`ReferenceType`](../../doc/models/reference-type.md) | Template, Required | - |
| `id` | `long` | Template, Required | - |

## Response Type

**204**: MerchantDefinedField deleted

`Task`

## Example Usage

```csharp
ReferenceType referenceType = ReferenceType.Donation;
long id = 112L;
try
{
    await merchantDefinedFieldsController.DeleteMerchantDefinedFieldsDefinitionsAsync(
        referenceType,
        id
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

