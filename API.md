## Introduction

Server status API is considered work in progress as of [ 9f7e15f](https://github.com/Pryx/server-status/commit/9f7e15fcd1d900108cbb0b3cad4bdc5ecf8b741b) commit. These APIs will still be subject to change, although I expect I will only add more options. The goal right now is to enable another website or computer program to pull data from Server status about current service availability and possibly upcoming maintenance. When talking about parameters, they are assumed sent by GET method, unless specified otherwise.

### Status api
```/api/status.php```

_Returns:_ Array of JSON encoded objects / JSON encoded object
```
[
  {
     "id": <integer>,
     "name": <String>, //Service name
     "status": <Int>, //Status ENUM
     "status_string": <String> //Status string that is normally displayed in the overview
  }
]
```

**Parameters**
* `lang` (**String**) - language you want the status strings be in `[a-z]*([_-][A-Z]*)?` format where lowercase is language and uppercase is locale. 
* `id` (**Int**) - id of service you want to get status of

### Incident api
```/api/incidents.php```

_Returns:_ 
```
{
    "more": <boolean>, //true if there is more results than was the limit
    "incidents": <array of incidents>
    [
        {
            "id": <Int>,
            "date": <Timestamp>,
            "end_date": <Timestamp>,
            "text": <String>, //Incident content
            "type": <Int>, //Type enum
            "title": <String>, //Incident title
            "username": <String>
        }
    ]
}

//Types
0: Major outage
1: Minor outage
2: Planned maintenance
3: Operational
```

**Parameters**
* `lang` (**String**) - language you want the status strings be in `[a-z]*([_-][A-Z]*)?` format where lowercase is language and uppercase is locale. 
* `future` (**Boolean**) - true if you want to get planned maintenance
* `limit` (**Int**) - max number of returned results
* `offset` (**Int**) - offset