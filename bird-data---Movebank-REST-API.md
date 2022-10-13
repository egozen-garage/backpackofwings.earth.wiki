
# Full documentation of Movebank REST API
https://github.com/movebank/movebank-api-doc


#### Detailed description of download interface to build calls to the Movebank database:
https://github.com/movebank/movebank-api-doc/blob/master/movebank-api.md


## Information about Jonas
      "study_id": 10449318,
      "individual_local_identifier": "HL457 (3083)", URL Encoding > "HL457%20%283083%29"
      "individual_taxon_canonical_name": "Ciconia ciconia",
      "sensor_type_id": 653,
      "sensor_id": 10754007,
      "individual_id": 10792907,
      "tag_id": 10754006,

tag_local_identifier=3083

## Examples of accessing the database using HTTP/CSV requests

#### Get information about tag sensors in a study
`https://www.movebank.org/movebank/service/direct-read?entity_type=sensor&tag_study_id=10449318`


#### Get study attributes for a sensor in a study
`https://www.movebank.org/movebank/service/direct-read?entity_type=study_attribute&study_id=10449318&sensor_type_id=653`

#### **Get event data with all event-level attributes (>800mb)**
`https://www.movebank.org/movebank/service/direct-read?entity_type=event&study_id=10449318&attributes=all`


#### get all data from Jonas
you need: study_id, local_identifier

`https://www.movebank.org/movebank/service/direct-read?entity_type=event&study_id=10449318&local_identifier=10792907`


#### Get event data for a specified time period
you need: study_id, individual_id, timestamp_start,timestamp_end

`https://www.movebank.org/movebank/service/direct-read?entity_type=event&study_id=10449318&individual_id=10792907&timestamp_start=20220701000000000&timestamp_end=20220714000000000`

Timestamps should be provided in the format yyyyMMddHHmmssSSS



## Accessing the database using JSON/JavaScript requests

begin with `https://www.movebank.org/movebank/service/public/json?` 

#### Example: Get last 5 entries of all birds
`https://www.movebank.org/movebank/service/public/json?&study_id=10449318&individual_id=10792907&max_events_per_individual=5&sensor_type=gps`


***

#### Jonas long distance events
`https://www.movebank.org/movebank/service/public/json?&study_id=10449318&individual_local_identifiers=HL457%20%283083%29&sensor_type=gps&event_reduction_profile=EURING_02`


#### Jonas last 30 days - only GPS and timestamp
`https://www.movebank.org/movebank/service/public/json?&study_id=10449318&individual_local_identifiers=HL457%20%283083%29&sensor_type=gps&event_reduction_profile=EURING_03`

#### Jonas last 30 days - show all attributes 
`https://www.movebank.org/movebank/service/public/json?&study_id=10449318&individual_local_identifiers=HL457%20%283083%29&sensor_type=gps&event_reduction_profile=EURING_03&attributes=all`

#### Jonas last 30 days - show temperature attributes 
`https://www.movebank.org/movebank/service/public/json?&study_id=10449318&individual_local_identifiers=HL457%20%283083%29&sensor_type=gps&event_reduction_profile=EURING_03&attributes=eobs_temperature`



#### Jonas latest location
`https://www.movebank.org/movebank/service/public/json?&study_id=10449318&individual_local_identifiers=HL457%20%283083%29&sensor_type=gps&max_events_per_individual=1&sensor_type=gps`



#### Jonas daily events
`https://www.movebank.org/movebank/service/public/json?&study_id=10449318&individual_local_identifiers=HL457%20%283083%29&sensor_type=gps&event_reduction_profile=EURING_01`