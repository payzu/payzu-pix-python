# WithdrawBatchFinishedEventSummary

Quantidade e valor dos itens por situação. Só vêm as situações com algum item.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**processed** | [**WithdrawBatchFinishedEventSummaryProcessed**](WithdrawBatchFinishedEventSummaryProcessed.md) |  | [optional] 
**refused** | [**WithdrawBatchFinishedEventSummaryRefused**](WithdrawBatchFinishedEventSummaryRefused.md) |  | [optional] 

## Example

```python
from payzu_pix.models.withdraw_batch_finished_event_summary import WithdrawBatchFinishedEventSummary

# TODO update the JSON string below
json = "{}"
# create an instance of WithdrawBatchFinishedEventSummary from a JSON string
withdraw_batch_finished_event_summary_instance = WithdrawBatchFinishedEventSummary.from_json(json)
# print the JSON string representation of the object
print(WithdrawBatchFinishedEventSummary.to_json())

# convert the object into a dict
withdraw_batch_finished_event_summary_dict = withdraw_batch_finished_event_summary_instance.to_dict()
# create an instance of WithdrawBatchFinishedEventSummary from a dict
withdraw_batch_finished_event_summary_from_dict = WithdrawBatchFinishedEventSummary.from_dict(withdraw_batch_finished_event_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


