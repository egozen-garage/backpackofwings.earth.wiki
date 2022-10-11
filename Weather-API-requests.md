# Set up Weather requests
## roadmap
1. server-side api call
   * setup backend app to implement tasks with `Express.js`
   * call weather api
   * save weather data

2. frontend api call
   * call backend through Express api
   * receive data
   * include data in Mapbox




## relevant data types:
* current country 
* closest city
* sunset time
* sunrise time
* local time
* current temp.
* max. temp.
* min. temp.
* air humidity
* air quality
* fire risk
* earthquake risk
* seismograph data

## API Services:
### [Tommorow](https://tomorrow.io/)
core api end point for free: [end points](https://docs.tomorrow.io/reference/data-layers-core)


### [openweathermap](https://openweathermap.org/)
### [Meteomatics](https://www.meteomatics.com/)

* Use: Non-commercial projects
* 1 single location per query
* 10 parameters with one query
* 500 queries per day
* 15 basic weather parameters, listed below:


<html>
<body>
<!--StartFragment-->

API parameter | Description
-- | --
wind_speed_10m:ms | Instantaneous wind speed at 10m above ground
wind_dir_10m:d | Instantaneous wind direction at 10m above ground in degrees
wind_gusts_10m_1h:ms | Wind gusts in 10 m in the previous 1h, in Beaufort(bft), kilometers/hour(km/h), knots(kn), meters/second(m/s)
wind_gusts_10m_24h:ms | Wind gusts in 10 m in the previous 24h, in Beaufort(bft), kilometers/hour(km/h), knots(kn), meters/second(m/s)
t_2m:C | Instantaneous temperature at 2m above ground in degrees Celsius (C), kelvin (K) or degree Fahrenheit (F)
t_max_2m_24h:C | Maximum temperature at 2m height in the previous 24h, in degrees Celsius (C), kelvin (K) or degree Fahrenheit (F)
t_min_2m_24h:C | Minimum temperature at 2m height in the previous 24h, in degrees Celsius (C), kelvin (K) or degree Fahrenheit (F)
msl_pressure:hPa | Mean sea level pressure in hectopascal (hPa) or pascal (Pa)
precip_1h:mm | Precipitation accumulated over the past hour in millimeter (equivalent to litres per square meter)
precip_24h:mm | Precipitation accumulated over the past 24 hours in millimeter (equivalent to litres per square meter)
weather_symbol_1h:idx | Weather symbol giving an overall impression of the weather state of the past hour. (see this sectionfor more information)
weather_symbol_24h:idx | Weather symbol giving an overall impression of the weather state of the past 24 hours. (see this section for more information)
uv:idx | UV index
sunrise:sql | Sunrise
sunset:sql | Sunset

<!--EndFragment-->
</body>
</html>

