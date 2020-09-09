# **Process Centric DB API**

**GET** /process_centric_db/retrieve/

GET parameters:

```json
{
  "type": "result",
  "ordinal": "",
  "number": "",
  "info": "",
  "Class": "",
  "DifficultyActivityPath": "",
  "ShopEnum": "",
  "intentName": "retrieve",
  "user_id": "0" 
}
```

or

```json
{
  "type": "search",
  "ordinal": "",
  "number": "",
  "info": "",
  "Class": "",
  "DifficultyActivityPath": "",
  "ShopEnum": "",
  "intentName": "retrieve",
  "user_id": "0" 
}
```

Response: **200**

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["LIST OF RESULTS"]
     }
  }] 
}
```

or

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["LIST OF SEARCHES"]
     }
  }] 
}
```

Response: **404**

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["No results to show"]
     }
  }] 
}
```

or

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["No search to show"]
     }
  }] 
}
```

**POST** /process_centric_db/save/

Body request: 

```json
{
 "context": {
              "comune": "",
              "comune.original": "",
              "checkin":"",
              "checkin.original": "",
              "subject":"",
              "subject.original": "",
              "region": "",
              "region.original": "",
              "poi_activity_from": "",
              "poi_activity_from.original": "",
              "poi_activity_to": "",
              "poi_activity_to.original": "",
              "path_number": "",
              "path_number.original": "",
              "information": [],
              "information.original": [],
              "shop_enum": "",
              "shop_enum.original": "",
              "path_difficulty": "",
              "path_difficulty.original": "",
              "info_equipment": "",
              "info_equipment.original": "",
              "durata": "",
              "durata.original": ""
            },
  "request_parameters": {
                          "ordinal": 1.0,
                          "type": "result",
                          "intentName": "save",
                          "user_id": "0"
                        },
  "query": 0
}
```

or

```json
{
 "context": {
              "comune": "",
              "comune.original": "",
              "checkin":"",
              "checkin.original": "",
              "subject":"",
              "subject.original": "",
              "region": "",
              "region.original": "",
              "poi_activity_from": "",
              "poi_activity_from.original": "",
              "poi_activity_to": "",
              "poi_activity_to.original": "",
              "path_number": "",
              "path_number.original": "",
              "information": [],
              "information.original": [],
              "shop_enum": "",
              "shop_enum.original": "",
              "path_difficulty": "",
              "path_difficulty.original": "",
              "info_equipment": "",
              "info_equipment.original": "",
              "durata": "",
              "durata.original": ""
            },
  "request_parameters": {
                          "ordinal": 1.0,
                          "type": "search",
                          "intentName": "save",
                          "user_id": "0"
                        },
  "query": 0
}
```

Response: **201**

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["Result is saved successfully!"]
     }
  }] 
}
```

or 

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["Search is saved successfully!"]
     }
  }] 
}
```

Response: **200**

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["The result is already saved!"]
     }
  }] 
}
```

or

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["The search is already saved!"]
     }
  }] 
}
```

Response: **404**

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["No result found to save!"]
     }
  }] 
}
```

or

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["No search found to save!"]
     }
  }] 
}
```

Response: **500**

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["ERROR: Something was wrong!"]
     }
  }] 
}
```

**POST** /process_centric_db/delete/

Body request:

```json
{
  "type": "result", 
  "Info": "", 
  "number": 0, 
  "ordinal": 0, 
  "Class": "", 
  "DifficultyActivityPath": "", 
  "ShopEnum": "", 
  "intentName": "delete", 
  "user_id": 0
}
```

or

```json
{
  "type": "search", 
  "Info": "", 
  "number": 0, 
  "ordinal": 0, 
  "Class": "", 
  "DifficultyActivityPath": "", 
  "ShopEnum": "", 
  "intentName": "delete", 
  "user_id": 0
}
```

Response: **200**

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["The result is successfully deleted!"]
     }
  }] 
}
```

or

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["The search is successfully deleted!"]
     }
  }] 
}
```

Response: **404**

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["No result to delete"]
     }
  }] 
}
```

or

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["No search to delete"]
     }
  }] 
}
```

or

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["Result not found!"]
     }
  }] 
}
```

or

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["Search not found!"]
     }
  }] 
}
```

Response: **500**

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["ERROR: Something was wrong!"]
     }
  }] 
}
```
