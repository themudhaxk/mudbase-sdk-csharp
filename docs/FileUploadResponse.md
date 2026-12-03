# Mudbase.SDK.Model.FileUploadResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | **bool** | Whether the upload succeeded. | [optional] 
**Message** | **string** |  | [optional] 
**File** | [**FileMetadata**](FileMetadata.md) |  | [optional] 
**Files** | [**List&lt;FileMetadata&gt;**](FileMetadata.md) | Uploaded file metadata array. The server returns an array even for a single-file upload. Populate from the server files field; fall back to [file] when files is absent. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

