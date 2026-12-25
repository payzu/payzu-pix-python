# WithdrawBatchFinishedEvent

O lote como está no momento do envio.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Identificador do lote na PayZu. | 
**client_reference** | **str** | Referência do lote. | 
**amount** | **float** | Valor total do lote, em reais. | 
**status** | **str** | &#x60;FINISHED&#x60;: todos os itens foram processados ou recusados. | 
**item_count** | **int** | Quantidade de itens do lote. | 
**summary** | [**WithdrawBatchFinishedEventSummary**](WithdrawBatchFinishedEventSummary.md) |  | 
**created_at** | **datetime** | Data da criação do lote, em ISO 8601. | 
**queued_at** | **datetime** | Data da entrada na fila de processamento. | 
**pending_at** | **datetime** | Data do início do processamento. | 
**finished_at** | **datetime** | Data do fim do processamento. | 
**updated_at** | **datetime** | Data da última atualização do lote ou de um item dele. | 

## Example

```python
from payzu_pix.models.withdraw_batch_finished_event import WithdrawBatchFinishedEvent

# TODO update the JSON string below
json = "{}"
# create an instance of WithdrawBatchFinishedEvent from a JSON string
withdraw_batch_finished_event_instance = WithdrawBatchFinishedEvent.from_json(json)
# print the JSON string representation of the object
print(WithdrawBatchFinishedEvent.to_json())

# convert the object into a dict
withdraw_batch_finished_event_dict = withdraw_batch_finished_event_instance.to_dict()
# create an instance of WithdrawBatchFinishedEvent from a dict
withdraw_batch_finished_event_from_dict = WithdrawBatchFinishedEvent.from_dict(withdraw_batch_finished_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


