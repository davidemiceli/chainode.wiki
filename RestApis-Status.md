# REST APIs - Status

Returns if the status of the peer is active (it is up and running).

### Endpoint

`GET` `/api/health`
  
### URL Params

  None

### Data Params

  None

### Success Response

```json
{"status":"active"}
```

### Sample Call

```bash
curl -X GET http://<peer-host>/api -H "Content-Type: application/json"
```