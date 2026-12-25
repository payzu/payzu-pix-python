# WithdrawBatchItemRefusedEventRefusal

Motivo da recusa.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error_code** | **str** | Código do erro. Consulte o catálogo de erros. | 
**message** | **str** | Texto do erro. | 

## Example

```python
from payzu_pix.models.withdraw_batch_item_refused_event_refusal import WithdrawBatchItemRefusedEventRefusal

# TODO update the JSON string below
json = "{}"
# create an instance of WithdrawBatchItemRefusedEventRefusal from a JSON string
withdraw_batch_item_refused_event_refusal_instance = WithdrawBatchItemRefusedEventRefusal.from_json(json)
# print the JSON string representation of the object
print(WithdrawBatchItemRefusedEventRefusal.to_json())

# convert the object into a dict
withdraw_batch_item_refused_event_refusal_dict = withdraw_batch_item_refused_event_refusal_instance.to_dict()
# create an instance of WithdrawBatchItemRefusedEventRefusal from a dict
withdraw_batch_item_refused_event_refusal_from_dict = WithdrawBatchItemRefusedEventRefusal.from_dict(withdraw_batch_item_refused_event_refusal_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


