# REST APIs - Status

Returns json data about the status of the peer.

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
curl -X GET http://172.25.255.50:8080/api -H "Content-Type: application/json"
```