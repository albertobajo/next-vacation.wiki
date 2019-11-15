API controllers inherits from `GeojsonApiController`. It adds `application/geo+json` content-type header to the response.


# activities_controller

With `eager_load` and activity `scopes` all the data is fetch with one query.

```
@activities = Activity.eager_load(:category, :location, :district, :opening_hours)
@activities = @activities.with_category(params['category']) if params['category']
@activities = @activities.with_district(params['district']) if params['district']
@activities = @activities.with_location(params['location']) if params['location']
```

# recommended_activities_controller

Similarly to the previous one, it uses two queries. Returns a 400 error if params are invalid.

```
are_params_valid = params['from'].present? && params['to'].present? && params['category'].present?

if are_params_valid
    @activity = Activity.includes(:category, :location, :district)
                        .with_category(params['category'])
                        .from_to(DateTime.parse(params['from']), DateTime.parse(params['to']))
                        .order(minutes_spent: :desc)
                        .first

    render json: {} if @activity.blank?
else
    render json: {}, status: :bad_request
end
```
