# Demo

## Prerequisites:
- Road weather iOS App (Android unsupported at the moment because the Android app requires fetching data from portal)
- [Postman](https://www.getpostman.com/)

 ## Setup
 1. Start Postman and create a new request. Set type to **POST** and server address to `http://52.73.88.24:8010/push_event`
 2. Select **Body** below the server field and select **raw**, and set type to `JSON (application/json)`
3. The ARM has been set up with the following policies: 
    `moderate_hazard_alert.yml`:
    ```
    stream_ids :
      - moderate_hazard
    owner: test_truweather_demo1@email.com
    baseline_filter: "1"
    policies:
      - condition: "1"
        message: "Moderate hazard within 500 meters"
        title: "New road weather alert"
        context : and(distance_between_points(~geoLocationCurrent, ${moderate_hazard->location}, 0, 500), eq(~accountID, "edu.umass.arun.RealTimeRoadWeather"))
      - condition: "1"
        message: "Moderate hazard within 1km"
        title: "New road weather alert"
        context : and(distance_between_points(~geoLocationCurrent, ${moderate_hazard->location}, 501, 1000), eq(~accountID, "edu.umass.arun.RealTimeRoadWeather"))
      - condition: "1"
        message: "Moderate hazard within 2km"
        title: "New road weather alert"
        context : and(distance_between_points(~geoLocationCurrent, ${moderate_hazard->location}, 1001, 2000), eq(~accountID, "edu.umass.arun.RealTimeRoadWeather"))
    ```
    **Description**: Baseline filter and conditions are always true. There are three distance ranges in three policies, which will be queried according to user preference. For example, last policy context only selects users between `1001` and `2000` meters from a moderate hazard location.
    `severe_hazard_alert.yml`:
    ```
    stream_ids :
      - severe_hazard
    owner: test_truweather_demo1@email.com
    baseline_filter: "1"
    policies:
      - condition: "1"
        title: "New road weather alert"
        message: "Severe hazard within 500 meters"
        context : and(distance_between_points(~geoLocationCurrent, ${severe_hazard->location}, 0, 500), eq(~accountID, "edu.umass.arun.RealTimeRoadWeather"))
    
      - condition: "1"
        title: "New road weather alert"
        message: "Severe hazard within 1km"
        context : and(distance_between_points(~geoLocationCurrent, ${severe_hazard->location}, 501, 1000), eq(~accountID, "edu.umass.arun.RealTimeRoadWeather"))
    
      - condition: "1"
        title: "New road weather alert"
        message: "Severe hazard within 2km"
        context : and(distance_between_points(~geoLocationCurrent, ${severe_hazard->location}, 1001, 2000), eq(~accountID, "edu.umass.arun.RealTimeRoadWeather"))
    ```
    **Description**: Very similar to the description for `moderate_hazard`

    `road_temperature_alert.yml`:
    ```
    stream_ids :
      - moderate_hazard
      - road_temperature
    owner: test_truweather_demo1@email.com
    baseline_filter: "${road_temperature->value} <= 30"
    policies:
      - condition: "${road_temperature->value} <= 30"
        title: "New road weather alert"
        message: "Severe Hazard and Probable Black Ice"
        context : and(distance_between_points(~geoLocationCurrent, ${moderate_hazard->location}, 0, 2000), eq(~accountID, "edu.umass.arun.RealTimeRoadWeather"), gt(~attributes.roadTemperature, ${road_temperature->value}))
    ```
    **Description**: Baseline filter only selects incoming events whose temperature value is less than or equal to 30. There is only one policy that selects all users who are within 2000 meters of a moderate hazard **and** whose road temperature preference is less than that of incoming event road temperature value.
    
4. Streams: There are three streams, `moderate_hazard`, `severe_hazard` and `road_temperature`. The expected data format for each is shown below:

    `moderate_hazard`:
    ```
        {
        	"event_id":"123456",
        	"stream_id":"moderate_hazard",
        	"event_data":
        	{
        		"location": {"coordinates":[-72.52754392581889,42.35052314479902],"type":"Point"}
        	}
        }
    ```

    `severe_hazard`:
    ```
        {
        	"event_id":"123456",
        	"stream_id":"severe_hazard",
        	"event_data":
        	{
        		"location": {"coordinates":[-72.52754392581889,42.35052314479902],"type":"Point"}
        	}
        }
    ```

    `road_temperature`:
    ```
    {
    	"event_id":"123456",
    	"stream_id":"moderate_hazard",
    	"event_data":
    	{
    		"location": {"coordinates":[-72.52754392581889,42.35052314479902],"type":"Point"}
    	}
    }
    ```
## Experiment
1. Fill in postman "raw" field with sample event data for severe hazard. Change location of severe hazard appropriately (You can change first digit after decimal point). FYI, CS location building is at `[-72.531218, 42.395452]`. Set your preference in app for "severe_hazard" to something small, say 200 or 300. Issue **send** in postman and you should see notification arrive. 
2. Same as 1, but use "moderate_hazard" instead. 
3. Now, set event location to some place away (say, South Amherst, at `[-72.5283814,14, 42.3287737]`) for both events. Sending such an event should not send you any alert.
4. From road_temperature policy, we see that it also depends on `moderate_hazard`, so ensure that at least one event of moderate_hazard has been sent. Set `road_temperature` preference in the app to 20 and issue events with temperature values 35, 30 and 25 one after the other. You should see no notification arrive, because your preference is below 20. Now set `road_temperature` preference in app to 35 and issue events for 35, 30 and 25. You should see <No notification>, <Notification> and <Notification> respectively.
## Known issues:
If you send any alert without some of the required fields used in the computation of conditional expressions, you will see an "error" response with the type of exception. This isn't very descriptive at the moment, but the server continues without crashing as it should.