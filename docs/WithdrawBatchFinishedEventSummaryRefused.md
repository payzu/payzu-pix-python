# WithdrawBatchFinishedEventSummaryRefused

Itens recusados.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** | Quantidade de itens. | 
**amount** | **float** | Soma dos itens, em reais. | 

## Example

```python
from payzu_pix.models.withdraw_batch_finished_event_summary_refused import WithdrawBatchFinishedEventSummaryRefused

# TODO update the JSON string below
json = "{}"
# create an instance of WithdrawBatchFinishedEventSummaryRefused from a JSON string
withdraw_batch_finished_event_summary_refused_instance = WithdrawBatchFinishedEventSummaryRefused.from_json(json)
# print the JSON string representation of the object
print(WithdrawBatchFinishedEventSummaryRefused.to_json())

# convert the object into a dict
withdraw_batch_finished_event_summary_refused_dict = withdraw_batch_finished_event_summary_refused_instance.to_dict()
# create an instance of WithdrawBatchFinishedEventSummaryRefused from a dict
withdraw_batch_finished_event_summary_refused_from_dict = WithdrawBatchFinishedEventSummaryRefused.from_dict(withdraw_batch_finished_event_summary_refused_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


