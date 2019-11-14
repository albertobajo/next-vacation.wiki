There is a rake task for loading given JSON data.
* Receives a file path and a city name.
* Destroys previous activities for the given city.
* Populates the database.
```
rake activities:load[filepath,CityName]
```