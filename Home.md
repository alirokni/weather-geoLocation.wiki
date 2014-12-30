Welcome to the weather-geoLocation wiki!

The file structure is simple and as follows:
 - scripts/location-script.js
 - styles/location-style.js
 - geo-location.html

The code uses jquery for DOM manipulation and bootstrap for styling. Both can be added locally or within hosted CDN.

The JSON data is provided by http://openweathermap.org/ and an API key (APPID) is used as a parameter to request a url for asynchronous call to api.

In the application, The main function checks for support of geolocation (html5). If supported, getCurrentPosition() method is used to get the current position. The success function displays coordinates and calls passLocationCoordination() with latitude and longitude as parameters to get the openweathermap api with geo location coordination.

The failure function show error code and message on case of PERMISSION DENIED, otherwise, a search function is called.

The function searchLocationEnte() provides a search box and user can enter name of the city, country or zip-code. Search will create a query for getting the data from openweathermap api.

Finally, function passSearchLocation() is using query paramters to get the JSON data and displays the result if there is no error.


  