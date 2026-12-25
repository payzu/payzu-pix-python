# WithdrawBatchFinishedEventSummaryProcessed

Itens que viraram saque.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** | Quantidade de itens. | 
**amount** | **float** | Soma dos itens, em reais. | 

## Example

```python
from payzu_pix.models.withdraw_batch_finished_event_summary_processed import WithdrawBatchFinishedEventSummaryProcessed

# TODO update the JSON string below
json = "{}"
# create an instance of WithdrawBatchFinishedEventSummaryProcessed from a JSON string
withdraw_batch_finished_event_summary_processed_instance = WithdrawBatchFinishedEventSummaryProcessed.from_json(json)
# print the JSON string representation of the object
print(WithdrawBatchFinishedEventSummaryProcessed.to_json())

# convert the object into a dict
withdraw_batch_finished_event_summary_processed_dict = withdraw_batch_finished_event_summary_processed_instance.to_dict()
# create an instance of WithdrawBatchFinishedEventSummaryProcessed from a dict
withdraw_batch_finished_event_summary_processed_from_dict = WithdrawBatchFinishedEventSummaryProcessed.from_dict(withdraw_batch_finished_event_summary_processed_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


