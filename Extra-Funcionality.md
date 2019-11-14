# Do not recommend an outdoors activity on a rainy day

- I would add a weather filter, with a Weather model N:M associated with Location.
    - Sunny, windy, rainy, ... it would be possible look for weather and/or location.
- I would avoid to make implicit associations between weather and location because the user may feel confused with the results.

# Support getting information about activities in multiple cities
- Database schema is ready.
- I would change current `district` url parameter for a compose one, `Centro-Madrid`, `Centro-Barcelona`, ...
    - There should be a new activity scope `withDistrictCity(district_name, city_name)`

# Extend the recommendation API to fill the given time range with multiple activities
- I would get recursively the closest activity to the currently returned one which do not overlaps with it.
- A `position` url parameter could be added too, instead the longest duration criteria.
