Welcome to the weather-geoLocation wiki!

The file structure is simple and as follows:
 - scripts/location-script.js
 - styles/location-style.js
 - geo-location.html

The code uses jquery for DOM manipulation and bootstrap for styling. Both can be added locally or within hosted CDN.

The JSON data is provided by http://openweathermap.org/ and an API key (APPID) is used as a parameter to request a url for asynchronous call to api.

On load, intialCityWeatherReport() is executed with an initial city to show the weather as  a starting point. On DOM ready, click event handler of buttons will call either findMyLocationWeather() or searchLocationEnter().
findMyLocationWeather() checks for support of geolocation (html5). If supported, getCurrentPosition() method is used to get the current position. The success function displays coordination and calls findLocationCoordination() with latitude and longitude as parameters. the latter shows and hides related messages and calls call openWeatherApi via searchGetLocation(). The failure for findMyLocationWeather() shows error code and message on case of PERMISSION DENIED, otherwise, a search function is called.

The function getIPAddress handles http requests using API from http://ipinfo.io/ as chrome is disabled accessing geo location for security purposes.  

The function searchLocationEnter() provides a search box and user can enter name of the city, country or zip-code. Search will create a query for passing the data to searchGetLocation().

Finally, function searchGetLocation() is using query parameters to get the JSON data and displays the result if there is no error. it uses helper functions as followings:
 - accessLocation() // helper function to build weather query parameter
 - SetMessageTimer() // helper function for showing messages in a timely fashion
 - KelvinToFahrenheit() // helper function for temperature conversion of Kelvin to Fahrenheit



  