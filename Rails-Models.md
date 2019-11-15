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
* Activities should be open in this day.
* Activities duration should be less or equal than arrival/leaving difference.
* last_entry (close hour - activity duration) should be greater than or equal to arrival time.
* first_exit (open hour + activity duration) should be less than or equal to leaving time.

```
day = table[:day_of_week].in(arrival_time.wday)
duration = Activity.arel_table[:minutes_spent].lteq(minutes_available)
last_entry = table[:last_entry_at].gteq(arrival_time.seconds_since_midnight)
first_exit = table[:first_exit_at].lteq(leaving_time.seconds_since_midnight)
query = day.and(duration.and(last_entry.and(first_exit)))
```

### from_to
Activity candidates must meet one of those criteria:
* On the first day, activities last_entry should be greater than or equal to arrival time.
* On between days, all activities are added.
* On the last day, activities first exit should be less than or equal to leaving time.

```
# first day activities
from_day = table[:day_of_week].in(time_a.wday)
last_entry = table[:last_entry_at].gteq(time_a.seconds_since_midnight)
first_day = from_day.and(last_entry)

# in between days activities
in_between_days = (time_a...time_b).map(&:wday).uniq.drop(1)
in_between = table[:day_of_week].in(in_between_days)

# last day activities
to_day = table[:day_of_week].in(time_b.wday)
first_exit = table[:first_exit_at].lteq(time_b.seconds_since_midnight)
last_day = to_day.and(first_exit)

...

joins(left_outer_join).where(first_day.or(in_between.or(last_day)))
```