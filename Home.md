# **Process Centric DB API**

**GET** /process_centric_db/retrieve/

GET parameters:
* ordinal
* number
* info
* subject
* path_difficulty
* shop_enum

Response: 200

> 200 `{"fulfillmentMessages": [{"text": {"text": [LIST OF RESULTS]}}]}` or `{"fulfillmentMessages": [{"text": {"text": [LIST OF SEARCH]}}]}` or `{"fulfillmentMessages": [{"text": {"text": ["No search to show"]}}]}` or `{"fulfillmentMessages": [{"text": {"text": ["No results to show"]}}]}` or `{"fulfillmentMessages": [{"text": {"text": ["ERROR: Something was wrong!"]}}]}`

> 400 `{'fulfillmentMessages': [{'text': {'text': ["BAD REQUEST: type parameter not defined.\nTry to use the following sentences:\n- 'Save all results', 'Save the search' or 'Save the first result'\n- 'Delete all results', 'Delete all searches', 'Delete first result', 'Delete result with id 1', 'Delete first search' or 'Delete search with id 1'\n- 'Retrieve all results', 'Retrieve the first result', 'Give me the first local traditional shop result' or'Retrieve the first search'\n"]}}]}`

**POST** /process_centric_db/save/

Body request: `{
 'context': {
              'comune': string,
              'comune.original': string,
              'checkin': string,
              'checkin.original': string,
              'subject': string,
              'subject.original': string,
              'class_to': string,
              'class_to.original': string,
              'stop': string,
              'stop.original': string,
              'comune_from': string,
              'comune_from.original': string,
              'comune_to': string,
              'comune_to.original': string,
              'class_from': string,
              'class_from.original': string,
              'region': string,
              'region.original': string,
              'poi_activity_from': string,
              'poi_activity_from.original': string,
              'poi_activity_to': string,
              'poi_activity_to.original': string,
              'path_number': string,
              'path_number.original': string,
              'information': string,
              'information.original': string,
              'shop_enum': string,
              'shop_enum.original': string,
              'order': string,
              'order.original': string,
              'path_difficulty': string,
              'path_difficulty.original': string,
              'info_equipment': string,
              'info_equipment.original': string,
              'type_period': string,
              'type_period.original': string,
              'ordinal': int,
              'ordinal.original': int,
              'type': string,
              'type.original': string
            },
  'request_parameters': {
                          'ordinal': int,
                          'type': string,
                          'intentName': string
                        }
}`

Response:

> 200  `{"fulfillmentMessages": [{"text": {"text": ["Result is saved successfully!"]}}]}` or `{"fulfillmentMessages": [{"text": {"text": ["The result is already saved!"]}}]}` or `{"fulfillmentMessages": [{"text": {"text": ["No result found to save!"]}}]}` or `{"fulfillmentMessages": [{"text": {"text": ["ERROR: Something was wrong!"]}}]}`

> 400 `{'fulfillmentMessages': [{'text': {'text': ["BAD REQUEST: type parameter not defined.\nTry to use the following sentences:\n- 'Save all results', 'Save the search' or 'Save the first result'\n- 'Delete all results', 'Delete all searches', 'Delete first result', 'Delete result with id 1', 'Delete first search' or 'Delete search with id 1'\n- 'Retrieve all results', 'Retrieve the first result', 'Give me the first local traditional shop result' or'Retrieve the first search'\n"]}}]}`

**POST** /process_centric_db/delete/

Body request: {'ordinal': float, 'type': string, 'Info': string, 'number': int, 'Class': string, 'DifficultyActivityPath': string, 'ShopEnum': string, 'intentName': string}
Response:

> 200 `{"fulfillmentMessages": [{"text": {"text": ["The search is successfully deleted!"]}}]}` or `{"fulfillmentMessages": [{"text": {"text": ["The result is successfully deleted!"]}}]}` or `{"fulfillmentMessages": [{"text": {"text": ["Search table is empty"]}}]}` or `{"fulfillmentMessages": [{"text": {"text": ["Result table is empty"]}}]}` or`{"fulfillmentMessages": [{"text": {"text": ["Search not found!"]}}]}` or `{"fulfillmentMessages": [{"text": {"text": ["Result not found!"]}}]}` or `{"fulfillmentMessages": [{"text": {"text": ["ERROR: Something was wrong!"]}}]}`

> 400 `{'fulfillmentMessages': [{'text': {'text': ["BAD REQUEST: type parameter not defined.\nTry to use the following sentences:\n- 'Save all results', 'Save the search' or 'Save the first result'\n- 'Delete all results', 'Delete all searches', 'Delete first result', 'Delete result with id 1', 'Delete first search' or 'Delete search with id 1'\n- 'Retrieve all results', 'Retrieve the first result', 'Give me the first local traditional shop result' or'Retrieve the first search'\n"]}}]}`
