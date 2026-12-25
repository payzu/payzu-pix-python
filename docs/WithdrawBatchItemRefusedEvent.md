# WithdrawBatchItemRefusedEvent

O item do lote como está no momento do envio.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Identificador do item na PayZu. | 
**batch_id** | **str** | Identificador do lote. É o &#x60;id&#x60; do aviso &#x60;WITHDRAW_BATCH_FINISHED&#x60;. | 
**position** | **int** | Posição do item no lote. | 
**client_reference** | **str** | Referência do item. | 
**amount** | **float** | Valor do item, em reais. | 
**pix_key** | **str** | Chave Pix de destino. | 
**pix_type** | **str** | Tipo da chave: &#x60;cpf&#x60;, &#x60;cnpj&#x60;, &#x60;email&#x60;, &#x60;phone&#x60; ou &#x60;evp&#x60; (chave aleatória). | 
**description** | **str** | Descrição informada no item. | 
**virtual_account** | **str** | A subconta virtual informada no item. | 
**status** | **str** | &#x60;REFUSED&#x60;: o item foi recusado e não virou saque. | 
**refusal** | [**WithdrawBatchItemRefusedEventRefusal**](WithdrawBatchItemRefusedEventRefusal.md) |  | 
**created_at** | **datetime** | Data da criação do item, em ISO 8601. | 
**queued_at** | **datetime** | Data da entrada na fila de processamento. | 
**refused_at** | **datetime** | Data da recusa. | 
**updated_at** | **datetime** | Data da última atualização do item. | 

## Example

```python
from payzu_pix.models.withdraw_batch_item_refused_event import WithdrawBatchItemRefusedEvent

# TODO update the JSON string below
json = "{}"
# create an instance of WithdrawBatchItemRefusedEvent from a JSON string
withdraw_batch_item_refused_event_instance = WithdrawBatchItemRefusedEvent.from_json(json)
# print the JSON string representation of the object
print(WithdrawBatchItemRefusedEvent.to_json())

# convert the object into a dict
withdraw_batch_item_refused_event_dict = withdraw_batch_item_refused_event_instance.to_dict()
# create an instance of WithdrawBatchItemRefusedEvent from a dict
withdraw_batch_item_refused_event_from_dict = WithdrawBatchItemRefusedEvent.from_dict(withdraw_batch_item_refused_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


