Devices.Reads:
- read:INTEGER*
- id:STRING
- eventDataType:STRING('read/telemetry')
- dataType:STRING
- data:NUMERIC
- timeStamp:STRING
- processed: BOOL


Devices:
- id: STRING
- name: STRING
- local: STRING


Device.Gateway.Clud:
- id:STRING
- eventDataType:STRING('read/telemetry')
- dataType:STRING
- data:NUMERIC
- timeStamp:STRING
- name:STRING
- local:STRING

- farmName:STRING
- farmGeoLocaton:STRING