
# Full docoumentation of Movebank REST API
https://github.com/movebank/movebank-api-doc


## Detailed description of download interface to build calls to the Movebank database:
https://github.com/movebank/movebank-api-doc/blob/master/movebank-api.md


## Information about Jonas
study_id `10449318`

deployment_id `HL457-3083`

local_identifier `10792907`

individual_id `921563543`



## Examples of accessing the database using HTTP/CSV requests
get all data from Jonas:

`https://www.movebank.org/movebank/service/direct-read?entity_type=event&study_id=10449318&local_identifier=10792907`



get data form individual_id (921563543) from the last 14 days:

`https://www.movebank.org/movebank/service/direct-read?entity_type=event&study_id=10449318&individual_id=921563543&timestamp_start=20220701000000000&timestamp_end=20220714000000000`