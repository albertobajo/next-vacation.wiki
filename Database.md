# E-R Diagram

![](https://i.imgur.com/aL5qKDO.jpg)

# Notes

* Given JSON data transformed into a normalized database schema.
* Activity duration stored as `minutes_spent`.
  * Maybe it would be better to store them as `seconds_spent`.
* OpeningHour:
  * `day_of_week` is an enum.
  * `first_exit_at` and `last_entry_at` are calculated based upon its activity.
  *  Maybe more than one opening hour per day.