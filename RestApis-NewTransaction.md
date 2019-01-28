# REST APIs - New transaction

Propose a new transaction as new block to be validated by other peers.

### Endpoint

`POST` `/api/block/propose`
  
### URL Params

  None

### Data Params

| Field | Optional | Type | Description |
| --- | --- | --- | --- |
| `data` | no | *string* | Transaction data (a json or a simple string) |

### Success Response

```json
true
```

### Sample Call

```bash
curl -X POST http://<peer-host>/api/block/propose -H "Content-Type: application/json" --data-binary '{"data": "Some block data"}' --compressed
```