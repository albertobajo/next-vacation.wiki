# Request Specs

There are two request specs, as many as endpoints.

## rspec/requests/api/v1/activities_spec.rb

With differente contexts, it is basically expected to:
- [x] Return a application/geo+json content-type
- [x] Return all information about the activities in GeoJSON format
- [x] Filter by category, location and district
- [x] Without categories returns all activities

## rspec/requests/api/v1/recommended_activity_spec.rb

With differente contexts, it is basically expected to:
- [x] Return a application/geo+json content-type
- [x] Return a single activity and all its details, in GeoJSON format
- [x] Be open to the public
- [x] Choose the one with the longest visit time that fits in the time range
- [x] Take visit duration into account

# Model Specs

Basic validations (presence, uniquness, numericality) in all models.

## rspec/models/activity_spec.rb

With differente contexts, there are two metods specially tested, `from_to` and `from_to_same_day`.
They are expected to:
- [x] Return activities that open and closes inside the time range
- [x] Return activities that opens out of the time range
- [x] Return activities that closes out of the time range
- [x] Discard activities that opens or closes in the time range if there is no time to visit them

There are two methods because I have not achieve yet how to make it works with only one. __And there will be more tests if any bugs appear__.