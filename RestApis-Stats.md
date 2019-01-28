# REST APIs - Stats

Returns statistics about the status of the peer.

### Endpoint

`GET` `/api/stats`
  
### URL Params

  None

### Data Params

  None

### Success Response

```json
{
  "status": "active",
  "peer": {
    "id": "0000",
    "role": "peer",
    "blockchain": "blockchain",
    "organization": "brandName"
  },
  "system": {
    "uptime": 2654,
    "mem": 16749039616,
    "freemem": 5853126656,
    "memoryUsage": {
      "rss": 53735424,
      "heapTotal": 24940544,
      "heapUsed": 19434776,
      "external": 174773
    }
  }
}
```

### Sample Call

```bash
curl -X GET http://172.25.255.50:8080/api/stats -H "Content-Type: application/json"
```