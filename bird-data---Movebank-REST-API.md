
# Full documentation of Movebank REST API
https://github.com/movebank/movebank-api-doc


#### Detailed description of download interface to build calls to the Movebank database:
https://github.com/movebank/movebank-api-doc/blob/master/movebank-api.md


## Information about Jonas
study_id `10449318`

tag_local_identifier `3083`

individual_local_identifier `HL457 (3083)`

deployment_id `HL457-3083`

local_identifier `10792907`

individual_id `921563543`



## Examples of accessing the database using HTTP/CSV requests
#### get all data from Jonas
you need: study_id, local_identifier

`https://www.movebank.org/movebank/service/direct-read?entity_type=event&study_id=10449318&local_identifier=10792907`


#### Get event data for a specified time period
you need: study_id, individual_id, timestamp_start,timestamp_end

`https://www.movebank.org/movebank/service/direct-read?entity_type=event&study_id=10449318&individual_id=921563543&timestamp_start=20220701000000000&timestamp_end=20220714000000000`

Timestamps should be provided in the format yyyyMMddHHmmssSSS
