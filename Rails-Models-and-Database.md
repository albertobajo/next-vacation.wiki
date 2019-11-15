# Models

Most interesting one is `Activity`.

## Activity

### Scopes

Easy and clean way of chaining functionality.

```
scope :with_category, lambda { |name|
  joins(:category).merge(Category.where(name: name))
}
scope :with_location, lambda { |name|
  joins(:location).merge(Location.where(name: name))
}
scope :with_district, lambda { |name|
  joins(:district).merge(District.where(name: name))
}
scope :with_city, lambda { |name|
  joins(district: :city).where(districts: { cities: { name: name } })
}
```

### from_to_same_day

Activity candidates must meet all those criteria:
* Activity should be open in this day.
* Activity duration should be less or equal than arriving/leaving difference.
* last_entry (close hour - activity duration) should be greater than or equal to arriving time.
* first_exit (open hour + activity duration) should be less than or equal to leaving time.
```
day = table[:day_of_week].in(arriving_time.wday)
duration = Activity.arel_table[:minutes_spent].lteq(minutes_available)
last_entry = table[:last_entry_at].gteq(arriving_time.seconds_since_midnight)
first_exit = table[:first_exit_at].lteq(leaving_time.seconds_since_midnight)
query = day.and(duration.and(last_entry.and(first_exit)))
```
### from_to

- El primer día basta con que la última entrada sea posterior a la llegada.
- En los días intermedios todos los eventos son posibles.
- El último día basta con que la primera salida sea anterior a la salida.