* Templates built with JBuilder.
  * Easy to write, easy to read.
  * Allows caching partials (not used in this project)
* There is an `_activity.json.jbuilder` partial used both in index and show template.
* `Activity` instance `opening_hours` are shown in this way:
  * Filtered by day of the week
  * There may be more than one opening hours per day
  ```
  json.opening_hours do
    %w[mo tu we th fr sa su].each do |day|
      json.set! day, activity.opening_hours.select { |h| h.day_of_week == day }.map(&:time_to_s)
    end
  end
  ```