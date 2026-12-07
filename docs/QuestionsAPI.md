# \QuestionsAPI

All URIs are relative to *https://api.spaciv.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateDatasetTemplatesCopy**](QuestionsAPI.md#CreateDatasetTemplatesCopy) | **Post** /v1/dataset-templates/{id}/copy | Copy a template question
[**CreateDatasets**](QuestionsAPI.md#CreateDatasets) | **Post** /v1/datasets | Create a question
[**CreateDatasetsCopy**](QuestionsAPI.md#CreateDatasetsCopy) | **Post** /v1/datasets/{id}/copy | Copy a question
[**DeleteDatasets**](QuestionsAPI.md#DeleteDatasets) | **Delete** /v1/datasets/{id} | Delete a question
[**GetDatasets**](QuestionsAPI.md#GetDatasets) | **Get** /v1/datasets/{id} | Get a question
[**ListDatasetTemplates**](QuestionsAPI.md#ListDatasetTemplates) | **Get** /v1/dataset-templates | List template questions
[**ListDatasets**](QuestionsAPI.md#ListDatasets) | **Get** /v1/datasets | List questions
[**UpdateDatasets**](QuestionsAPI.md#UpdateDatasets) | **Patch** /v1/datasets/{id} | Update a question



## CreateDatasetTemplatesCopy

> DatasetAddResponseBody CreateDatasetTemplatesCopy(ctx, id, templateCopyParamsWrapperBody)

Copy a template question



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/spacivapp/spaciv-go"
)

func main() {
	id := "id_example" // string | ID of the template question to copy.
	templateCopyParamsWrapperBody := *openapiclient.NewTemplateCopyParamsWrapperBody(false) // TemplateCopyParamsWrapperBody | 

	client := openapiclient.NewAPIKeyClient(os.Getenv("SPACIV_API_KEY"))
	resp, err := client.Questions.CreateDatasetTemplatesCopy(context.Background(), id, templateCopyParamsWrapperBody)
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `Questions.CreateDatasetTemplatesCopy`: %v\n", err)
	}
	fmt.Fprintf(os.Stdout, "Response from `Questions.CreateDatasetTemplatesCopy`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | ID of the template question to copy. | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateDatasetTemplatesCopyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **templateCopyParamsWrapperBody** | [**TemplateCopyParamsWrapperBody**](TemplateCopyParamsWrapperBody.md) |  | 

### Return type

[**DatasetAddResponseBody**](DatasetAddResponseBody.md)

### Authorization

[accessToken](../README.md#accessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateDatasets

> DatasetAddResponseBody CreateDatasets(ctx, datasetCreate)

Create a question



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/spacivapp/spaciv-go"
)

func main() {
	datasetCreate := *openapiclient.NewDatasetCreate(false, "Name_example", []openapiclient.QuestionStepRequest{openapiclient.QuestionStepRequest{QuestionStepOneOf1: openapiclient.NewQuestionStepOneOf1(*openapiclient.NewContentStep("Details_example", "DetailsHeading_example", int32(123), "Heading_example", false, "Image_example", []string{"Paragraphs_example"}))}}) // DatasetCreate | 

	client := openapiclient.NewAPIKeyClient(os.Getenv("SPACIV_API_KEY"))
	resp, err := client.Questions.CreateDatasets(context.Background(), datasetCreate)
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `Questions.CreateDatasets`: %v\n", err)
	}
	fmt.Fprintf(os.Stdout, "Response from `Questions.CreateDatasets`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateDatasetsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **datasetCreate** | [**DatasetCreate**](DatasetCreate.md) |  | 

### Return type

[**DatasetAddResponseBody**](DatasetAddResponseBody.md)

### Authorization

[accessToken](../README.md#accessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateDatasetsCopy

> DatasetAddResponseBody CreateDatasetsCopy(ctx, id, datasetCopyParamsWrapperBody)

Copy a question



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/spacivapp/spaciv-go"
)

func main() {
	id := "id_example" // string | ID of the question to copy.
	datasetCopyParamsWrapperBody := *openapiclient.NewDatasetCopyParamsWrapperBody("Name_example") // DatasetCopyParamsWrapperBody | 

	client := openapiclient.NewAPIKeyClient(os.Getenv("SPACIV_API_KEY"))
	resp, err := client.Questions.CreateDatasetsCopy(context.Background(), id, datasetCopyParamsWrapperBody)
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `Questions.CreateDatasetsCopy`: %v\n", err)
	}
	fmt.Fprintf(os.Stdout, "Response from `Questions.CreateDatasetsCopy`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | ID of the question to copy. | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateDatasetsCopyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **datasetCopyParamsWrapperBody** | [**DatasetCopyParamsWrapperBody**](DatasetCopyParamsWrapperBody.md) |  | 

### Return type

[**DatasetAddResponseBody**](DatasetAddResponseBody.md)

### Authorization

[accessToken](../README.md#accessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteDatasets

> DeleteDatasets(ctx, id)

Delete a question



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/spacivapp/spaciv-go"
)

func main() {
	id := "id_example" // string | 

	client := openapiclient.NewAPIKeyClient(os.Getenv("SPACIV_API_KEY"))
	err := client.Questions.DeleteDatasets(context.Background(), id)
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `Questions.DeleteDatasets`: %v\n", err)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteDatasetsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[accessToken](../README.md#accessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetDatasets

> DatasetChangelogBody GetDatasets(ctx, id)

Get a question



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/spacivapp/spaciv-go"
)

func main() {
	id := "id_example" // string | 

	client := openapiclient.NewAPIKeyClient(os.Getenv("SPACIV_API_KEY"))
	resp, err := client.Questions.GetDatasets(context.Background(), id)
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `Questions.GetDatasets`: %v\n", err)
	}
	fmt.Fprintf(os.Stdout, "Response from `Questions.GetDatasets`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetDatasetsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**DatasetChangelogBody**](DatasetChangelogBody.md)

### Authorization

[accessToken](../README.md#accessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListDatasetTemplates

> GetDatasetListRes ListDatasetTemplates(ctx)

List template questions



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/spacivapp/spaciv-go"
)

func main() {

	client := openapiclient.NewAPIKeyClient(os.Getenv("SPACIV_API_KEY"))
	resp, err := client.Questions.ListDatasetTemplates(context.Background())
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `Questions.ListDatasetTemplates`: %v\n", err)
	}
	fmt.Fprintf(os.Stdout, "Response from `Questions.ListDatasetTemplates`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListDatasetTemplatesRequest struct via the builder pattern


### Return type

[**GetDatasetListRes**](GetDatasetListRes.md)

### Authorization

[accessToken](../README.md#accessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListDatasets

> GetDatasetListRes ListDatasets(ctx)

List questions



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/spacivapp/spaciv-go"
)

func main() {

	client := openapiclient.NewAPIKeyClient(os.Getenv("SPACIV_API_KEY"))
	resp, err := client.Questions.ListDatasets(context.Background())
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `Questions.ListDatasets`: %v\n", err)
	}
	fmt.Fprintf(os.Stdout, "Response from `Questions.ListDatasets`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListDatasetsRequest struct via the builder pattern


### Return type

[**GetDatasetListRes**](GetDatasetListRes.md)

### Authorization

[accessToken](../README.md#accessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateDatasets

> map[string]interface{} UpdateDatasets(ctx, id, datasetModify, params)

Update a question



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/spacivapp/spaciv-go"
)

func main() {
	id := "id_example" // string | 
	datasetModify := *openapiclient.NewDatasetModify(false, []openapiclient.QuestionStepRequest{openapiclient.QuestionStepRequest{QuestionStepOneOf1: openapiclient.NewQuestionStepOneOf1(*openapiclient.NewContentStep("Details_example", "DetailsHeading_example", int32(123), "Heading_example", false, "Image_example", []string{"Paragraphs_example"}))}}) // DatasetModify | 

	client := openapiclient.NewAPIKeyClient(os.Getenv("SPACIV_API_KEY"))
	resp, err := client.Questions.UpdateDatasets(context.Background(), id, datasetModify, nil)
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `Questions.UpdateDatasets`: %v\n", err)
	}
	fmt.Fprintf(os.Stdout, "Response from `Questions.UpdateDatasets`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateDatasetsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **ifMatch** | **string** | The question&#39;s ETag when it was read. The change is saved only if the question has not changed since. | 
 **datasetModify** | [**DatasetModify**](DatasetModify.md) |  | 

### Return type

**map[string]interface{}**

### Authorization

[accessToken](../README.md#accessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

